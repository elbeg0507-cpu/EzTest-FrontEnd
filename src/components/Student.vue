<script setup lang="ts">
import axios from 'axios'
import * as XLSX from 'xlsx'
import { computed, onMounted, reactive, ref } from 'vue'

const data = reactive({
  name: '',
  cls: '',
})

const isSubmitting = ref(false)
const isImporting = ref(false)
const importMessage = ref('')
const importError = ref('')

interface ExcelStudentRow {
  name: string
  cls: string
}

async function create() {
  try {
    isSubmitting.value = true
    const response = await axios.post('http://localhost:4000/api/student/create', data)
    console.log(response.data)
    if (response.status === 200) {
      data.name = ''
      data.cls = ''
      await getAll()
    }
  } catch (error) {
    console.error(error)
  } finally {
    isSubmitting.value = false
  }
}
interface StudentI {
  name: string
  class: string
}

const students = reactive<StudentI[]>([])

const studentCount = computed(() => students.length)
const classCount = computed(() => new Set(students.map((student) => student.class)).size)

async function getAll() {
  try {
    const response = await axios.post<StudentI[]>('http://localhost:4000/api/student/getAll')
    Object.assign(students, response.data)
  } catch (error) {
    console.error(error)
  }
}

function normalizeHeader(value: unknown) {
  return String(value ?? '')
    .trim()
    .toLowerCase()
    .replace(/\s+/g, '')
}

function parseExcelRows(rows: unknown[][]): ExcelStudentRow[] {
  if (!rows.length) {
    return []
  }

  const headerRow = rows[0] ?? []
  const bodyRows = rows.slice(1)
  const normalizedHeaders = headerRow.map(normalizeHeader)

  const nameIndex = normalizedHeaders.findIndex((header) =>
    ['name', 'studentname', 'ner', 'surname', 'ovogner', 'сурагчийннэр', 'нэр'].includes(header),
  )
  const classIndex = normalizedHeaders.findIndex((header) =>
    ['class', 'cls', 'angi', 'анги', 'classname', 'бүлэг'].includes(header),
  )

  const hasNamedHeaders = nameIndex >= 0 && classIndex >= 0

  return (hasNamedHeaders ? bodyRows : rows)
    .map((row) => {
      const rawName = row[hasNamedHeaders ? nameIndex : 0]
      const rawClass = row[hasNamedHeaders ? classIndex : 1]

      return {
        name: String(rawName ?? '').trim(),
        cls: String(rawClass ?? '').trim(),
      }
    })
    .filter((row) => row.name && row.cls)
}

async function handleExcelImport(event: Event) {
  const input = event.target as HTMLInputElement
  const file = input.files?.[0]

  importMessage.value = ''
  importError.value = ''

  if (!file) {
    return
  }

  try {
    isImporting.value = true
    const buffer = await file.arrayBuffer()
    const workbook = XLSX.read(buffer, { type: 'array' })
    const firstSheetName = workbook.SheetNames[0]
    if (!firstSheetName) {
      importError.value = 'Excel файл дотор sheet олдсонгүй.'
      return
    }
    const firstSheet = workbook.Sheets[firstSheetName]
    if (!firstSheet) {
      importError.value = 'Сонгосон sheet-ийг уншиж чадсангүй.'
      return
    }
    const rows = XLSX.utils.sheet_to_json<unknown[]>(firstSheet, {
      header: 1,
      blankrows: false,
      defval: '',
    })

    const parsedRows = parseExcelRows(rows)

    if (!parsedRows.length) {
      importError.value =
        'Excel файлаас импортлох мөр олдсонгүй. Эхний 2 баганад нэр болон анги байхаар оруулна уу.'
      return
    }

    for (const row of parsedRows) {
      await axios.post('http://localhost:4000/api/student/create', row)
    }

    await getAll()
    importMessage.value = `${parsedRows.length} сурагчийг Excel-ээс амжилттай нэмлээ.`
  } catch (error) {
    console.error(error)
    importError.value = 'Excel файл унших эсвэл сурагчид нэмэх үед алдаа гарлаа.'
  } finally {
    isImporting.value = false
    input.value = ''
  }
}

onMounted(async () => {
  await getAll()
})
</script>
<template>
  <div class="student-container">
    <section class="hero-card">
      <div class="hero-copy">
        <p class="eyebrow">Student Management</p>
        <h1>Сурагчийн мэдээлэл</h1>
        <p class="hero-text">
          Анги болон сурагчийн нэрийг хурдан бүртгээд, доорх хүснэгтээс бүх мэдээллээ нэг
          дороос харна уу.
        </p>
      </div>
      <div class="hero-stats">
        <div class="stat-card">
          <span class="stat-label">Нийт сурагч</span>
          <strong class="stat-value">{{ studentCount }}</strong>
        </div>
        <div class="stat-card">
          <span class="stat-label">Нийт анги</span>
          <strong class="stat-value">{{ classCount }}</strong>
        </div>
      </div>
    </section>

    <section class="content-grid">
      <div class="form-card">
        <div class="section-heading">
          <h2>Шинэ сурагч нэмэх</h2>
          <p>Бүртгэлийн мэдээллээ оруулаад жагсаалтаа шууд шинэчилнэ.</p>
        </div>

        <div class="form-fields">
          <label class="field">
            <span>Сурагчийн нэр</span>
            <input v-model="data.name" type="text" placeholder="Жишээ: Бат-Эрдэнэ" />
          </label>

          <label class="field">
            <span>Анги</span>
            <input v-model="data.cls" type="text" placeholder="Жишээ: 10А" />
          </label>
        </div>

        <button class="submit-button" :disabled="isSubmitting" @click="create">
          {{ isSubmitting ? 'Илгээж байна...' : 'Сурагч нэмэх' }}
        </button>

        <div class="import-panel">
          <div class="import-copy">
            <h3>Excel-ээс оруулах</h3>
            <p>.xlsx, .xls файлд нэр болон анги гэсэн 2 багана байхад хангалттай.</p>
          </div>

          <label class="submit-button upload-field">
            <span>{{ isImporting ? 'Импорт хийж байна...' : 'Excel файл сонгох' }}</span>
            <input
              type="file"
              accept=".xlsx,.xls"
              :disabled="isImporting"
              @change="handleExcelImport"
            />
          </label>

          <p class="import-hint">Жишээ header: name + class, эсвэл Нэр + Анги</p>
          <p v-if="importMessage" class="import-status success">{{ importMessage }}</p>
          <p v-if="importError" class="import-status error">{{ importError }}</p>
        </div>
      </div>

      <div class="table-card">
        <div class="section-heading section-heading-row">
          <div>
            <h2>Сурагчдын жагсаалт</h2>
            <p>Одоогоор бүртгэлтэй бүх сурагчид.</p>
          </div>
          <div class="badge">{{ studentCount }} мөр</div>
        </div>

        <div v-if="students.length" class="table-wrapper">
          <table>
            <thead>
              <tr>
                <th>Анги</th>
                <th>Нэр</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(student, sindex) in students" :key="sindex">
                <td>
                  <span class="class-pill">{{ student.class }}</span>
                </td>
                <td>{{ student.name }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div v-else class="empty-state">
          <h3>Одоогоор сурагч бүртгэгдээгүй байна</h3>
          <p>Зүүн талын формоор анхны сурагчийг нэмээд жагсаалтаа эхлүүлээрэй.</p>
        </div>
      </div>
    </section>
  </div>
</template>
<style scoped>
.student-container {
  --page-bg: linear-gradient(135deg, #f6efe7 0%, #eef6ff 48%, #f5fbf7 100%);
  --card-bg: rgba(255, 255, 255, 0.84);
  --card-border: rgba(33, 53, 71, 0.08);
  --text-main: #1f2a37;
  --text-soft: #617083;
  --accent: #0f766e;
  --accent-strong: #115e59;
  --accent-soft: rgba(15, 118, 110, 0.12);
  --shadow-soft: 0 20px 45px rgba(31, 42, 55, 0.08);
  min-height: 100%;
  padding: 28px;
  background: var(--page-bg);
  color: var(--text-main);
}

.hero-card,
.form-card,
.table-card {
  backdrop-filter: blur(16px);
  background: var(--card-bg);
  border: 1px solid var(--card-border);
  border-radius: 28px;
  box-shadow: var(--shadow-soft);
}

.hero-card {
  display: flex;
  justify-content: space-between;
  gap: 24px;
  padding: 28px;
  margin-bottom: 24px;
  overflow: hidden;
  position: relative;
}

.hero-card::after {
  content: '';
  position: absolute;
  inset: auto -80px -80px auto;
  width: 220px;
  height: 220px;
  background: radial-gradient(circle, rgba(14, 165, 233, 0.18) 0%, rgba(14, 165, 233, 0) 72%);
  pointer-events: none;
}

.hero-copy {
  max-width: 640px;
}

.eyebrow {
  display: inline-block;
  margin-bottom: 10px;
  padding: 6px 12px;
  border-radius: 999px;
  background: rgba(17, 94, 89, 0.08);
  color: var(--accent-strong);
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.hero-copy h1 {
  font-size: clamp(2rem, 3.5vw, 3.3rem);
  line-height: 1.05;
  font-weight: 800;
  letter-spacing: -0.03em;
  margin-bottom: 12px;
}

.hero-text,
.section-heading p,
.field span,
.empty-state p,
.badge {
  color: var(--text-soft);
}

.hero-text {
  max-width: 56ch;
  font-size: 1rem;
}

.hero-stats {
  display: grid;
  grid-template-columns: repeat(2, minmax(140px, 1fr));
  gap: 14px;
  min-width: min(100%, 320px);
  align-self: center;
}

.stat-card {
  padding: 18px;
  border-radius: 22px;
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.92), rgba(239, 248, 247, 0.9));
  border: 1px solid rgba(15, 118, 110, 0.1);
}

.stat-label {
  display: block;
  margin-bottom: 8px;
  font-size: 0.9rem;
  color: var(--text-soft);
}

.stat-value {
  font-size: 2rem;
  line-height: 1;
  font-weight: 800;
  color: var(--accent-strong);
}

.content-grid {
  display: grid;
  grid-template-columns: minmax(280px, 360px) minmax(0, 1fr);
  gap: 24px;
}

.form-card,
.table-card {
  padding: 24px;
}

.section-heading {
  margin-bottom: 20px;
}

.section-heading h2 {
  font-size: 1.35rem;
  font-weight: 800;
  margin-bottom: 6px;
}

.section-heading-row {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 16px;
}

.badge {
  flex-shrink: 0;
  padding: 8px 12px;
  border-radius: 999px;
  background: rgba(31, 42, 55, 0.05);
  font-size: 0.9rem;
}

.form-fields {
  display: grid;
  gap: 16px;
  margin-bottom: 18px;
}

.field {
  display: grid;
  gap: 8px;
}

.field span {
  font-size: 0.92rem;
  font-weight: 700;
}

.field input {
  width: 100%;
  padding: 14px 16px;
  border: 1px solid rgba(31, 42, 55, 0.12);
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.92);
  color: var(--text-main);
  font-size: 0.98rem;
  transition:
    border-color 0.2s ease,
    box-shadow 0.2s ease,
    transform 0.2s ease;
}

.field input:focus {
  outline: none;
  border-color: rgba(15, 118, 110, 0.4);
  box-shadow: 0 0 0 4px rgba(15, 118, 110, 0.12);
  transform: translateY(-1px);
}

.submit-button {
  width: 100%;
  border: 0;
  border-radius: 18px;
  padding: 14px 18px;
  background: linear-gradient(135deg, var(--accent) 0%, #0ea5e9 100%);
  color: white;
  font-size: 1rem;
  font-weight: 800;
  cursor: pointer;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease,
    opacity 0.2s ease;
  box-shadow: 0 16px 24px rgba(14, 165, 233, 0.2);
}

.submit-button:hover {
  transform: translateY(-2px);
}

.submit-button:disabled {
  cursor: wait;
  opacity: 0.8;
}

.import-panel {
  display: grid;
  gap: 12px;
  margin-top: 18px;
  padding: 18px;
  border: 1px solid rgba(15, 118, 110, 0.12);
  border-radius: 22px;
  background: linear-gradient(180deg, rgba(244, 252, 250, 0.92), rgba(255, 255, 255, 0.88));
}

.import-copy h3 {
  margin: 0 0 4px;
  font-size: 1rem;
  font-weight: 800;
}

.import-copy p,
.import-hint {
  margin: 0;
  color: var(--text-soft);
  font-size: 0.9rem;
}

.upload-field {
  position: relative;
  display: flex;
  width: 100%;
  justify-content: center;
  align-items: center;
  box-sizing: border-box;
}

.upload-field:has(input:disabled) {
  cursor: wait;
  opacity: 0.8;
  box-shadow: none;
}

.upload-field input {
  position: absolute;
  inset: 0;
  opacity: 0;
  cursor: pointer;
}

.import-status {
  margin: 0;
  padding: 10px 12px;
  border-radius: 14px;
  font-size: 0.9rem;
  font-weight: 700;
}

.import-status.success {
  background: rgba(16, 185, 129, 0.12);
  color: #047857;
}

.import-status.error {
  background: rgba(239, 68, 68, 0.12);
  color: #b91c1c;
}

.table-wrapper {
  overflow: hidden;
  border-radius: 20px;
  border: 1px solid rgba(31, 42, 55, 0.08);
  background: rgba(255, 255, 255, 0.88);
}

table {
  width: 100%;
  border-collapse: collapse;
}

th,
td {
  padding: 16px 18px;
  text-align: left;
}

thead {
  background: rgba(31, 42, 55, 0.04);
}

th {
  font-size: 0.82rem;
  font-weight: 800;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--text-soft);
}

tbody tr {
  transition: background-color 0.18s ease;
}

tbody tr + tr td {
  border-top: 1px solid rgba(31, 42, 55, 0.06);
}

tbody tr:hover {
  background: rgba(15, 118, 110, 0.04);
}

.class-pill {
  display: inline-flex;
  align-items: center;
  padding: 6px 10px;
  border-radius: 999px;
  background: var(--accent-soft);
  color: var(--accent-strong);
  font-size: 0.88rem;
  font-weight: 800;
}

.empty-state {
  display: grid;
  place-items: center;
  min-height: 260px;
  text-align: center;
  padding: 24px;
  border: 1px dashed rgba(31, 42, 55, 0.14);
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.65);
}

.empty-state h3 {
  font-size: 1.2rem;
  font-weight: 800;
  margin-bottom: 8px;
}

@media (max-width: 960px) {
  .content-grid {
    grid-template-columns: 1fr;
  }

  .hero-card {
    flex-direction: column;
  }

  .hero-stats {
    min-width: 0;
  }
}

@media (max-width: 640px) {
  .student-container {
    padding: 16px;
  }

  .hero-card,
  .form-card,
  .table-card {
    padding: 18px;
    border-radius: 22px;
  }

  .hero-stats {
    grid-template-columns: 1fr;
  }

  .section-heading-row {
    flex-direction: column;
  }

  th,
  td {
    padding: 14px 12px;
  }
}
</style>
