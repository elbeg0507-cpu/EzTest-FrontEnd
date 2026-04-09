<script setup lang="ts">
import axios from 'axios'
import JSZip from 'jszip'
import { computed, onMounted, reactive, ref, watch } from 'vue'

const letters = ['', 'A', 'B', 'C', 'D', 'E']

const data = reactive({
  examName: '',
  as: 0,
  har: 0,
})

const shogloom = reactive<number[]>([])
const selectedStudents = ref<string[]>([])
const selectedClass = ref('')
const isSubmitting = ref(false)
const isDownloading = ref(false)

interface ExamModelResponse {
  image: string
}

interface StudentI {
  _id: string
  name: string
  class: string
}

const resultImage = ref<ExamModelResponse[]>([])
const students = reactive<StudentI[]>([])

watch(
  [() => data.as, () => data.har],
  ([as, har]) => {
    shogloom.length = as
    for (let i = 0; i < as; i++) {
      if (!shogloom[i]) {
        shogloom[i] = 0
      }
      if ((shogloom[i] ?? 0) > har) {
        shogloom[i] = 0
      }
    }
  },
  { immediate: true },
)

const answeredCount = computed(() => shogloom.filter((item) => item > 0).length)
const classOptions = computed(() =>
  [...new Set(students.map((student) => student.class).filter((className) => className?.trim()))].sort(),
)
const filteredStudents = computed(() =>
  selectedClass.value ? students.filter((student) => student.class === selectedClass.value) : students,
)
const selectedStudentDetails = computed(() =>
  selectedStudents.value
    .map((studentId) => students.find((student) => student._id === studentId))
    .filter((student): student is StudentI => Boolean(student)),
)
const canSubmit = computed(
  () =>
    data.examName.trim().length > 0 &&
    data.as > 0 &&
    data.har > 1 &&
    answeredCount.value === data.as &&
    selectedStudents.value.length > 0,
)

watch(selectedClass, (className) => {
  if (!className) {
    selectedStudents.value = []
    return
  }

  selectedStudents.value = students
    .filter((student) => student.class === className)
    .map((student) => student._id)
})

async function submit() {
  try {
    isSubmitting.value = true
    const response = await axios.post('http://localhost:4000/api/examModel/create', {
      examName: data.examName,
      questionNumber: data.as,
      answerNumber: data.har,
      modelResult: shogloom,
      studentIds: selectedStudents.value,
    })
    resultImage.value = response.data
  } catch (error) {
    console.error('Error submitting data:', error)
  } finally {
    isSubmitting.value = false
  }
}

function sanitizeFileName(value: string) {
  return value
    .trim()
    .replace(/[<>:"/\\|?*\x00-\x1f]/g, '')
    .replace(/\s+/g, '-')
    .replace(/-+/g, '-')
    .replace(/^-|-$/g, '')
}

function base64ToUint8Array(base64: string) {
  const binaryString = window.atob(base64)
  const bytes = new Uint8Array(binaryString.length)

  for (let i = 0; i < binaryString.length; i++) {
    bytes[i] = binaryString.charCodeAt(i)
  }

  return bytes
}

function triggerDownload(blob: Blob, fileName: string) {
  const downloadUrl = window.URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = downloadUrl
  link.download = fileName
  link.click()
  window.URL.revokeObjectURL(downloadUrl)
}

async function downloadAllMaterials() {
  if (!resultImage.value.length) {
    return
  }

  try {
    isDownloading.value = true
    const zip = new JSZip()
    const examFolderName = sanitizeFileName(data.examName) || 'shalgalt-materials'
    const examFolder = zip.folder(examFolderName)

    resultImage.value.forEach((image, index) => {
      const student = selectedStudentDetails.value[index]
      const studentName = sanitizeFileName(student?.name ?? `suragch-${index + 1}`)
      examFolder?.file(`${studentName}.png`, base64ToUint8Array(image.image))
    })

    const zipBlob = await zip.generateAsync({ type: 'blob' })
    triggerDownload(zipBlob, `${examFolderName}.zip`)
  } catch (error) {
    console.error('Error downloading exam materials:', error)
  } finally {
    isDownloading.value = false
  }
}

async function getAll() {
  try {
    const response = await axios.post<StudentI[]>('http://localhost:4000/api/student/getAll')
    Object.assign(students, response.data)
  } catch (error) {
    console.error(error)
  }
}

onMounted(async () => {
  await getAll()
})
</script>

<template>
  <div class="exam-page">
    <section class="hero-card">
      <div class="hero-copy">
        <p class="eyebrow">Шалгалт үүсгэх</p>
        <h1>Шалгалтын загвар, зөв хариулт, оролцох ангийг нэг дороос бэлдэнэ</h1>
        <p class="hero-text">
          Шалгалтын нэр, асуултын бүтэц, зөв хариултуудаа оруулаад тухайн шалгалтад оролцох
          ангийг сонгоно. Анги сонгоход тэр ангид бүртгэлтэй бүх сурагч автоматаар орно.
        </p>
      </div>

      <div class="hero-stats">
        <div class="stat-card">
          <span class="stat-label">Асуултын тоо</span>
          <strong class="stat-value">{{ data.as || 0 }}</strong>
        </div>
        <div class="stat-card">
          <span class="stat-label">Сонголтын тоо</span>
          <strong class="stat-value">{{ data.har || 0 }}</strong>
        </div>
        <div class="stat-card">
          <span class="stat-label">Сонгосон сурагч</span>
          <strong class="stat-value accent">{{ selectedStudents.length }}</strong>
        </div>
      </div>
    </section>

    <section class="content-grid">
      <aside class="sidebar-card">
        <div class="section-heading">
          <h2>Шалгалтын тохиргоо</h2>
          <p>Доорх мэдээллийг бөглөсний дараа зөв хариултын хүснэгт болон сурагчийн сонголт идэвхжинэ.</p>
        </div>

        <div class="form-fields">
          <label class="field">
            <span>Шалгалтын нэр</span>
            <input v-model="data.examName" type="text" placeholder="Жишээ: Математик 1-р улирал" />
          </label>

          <label class="field">
            <span>Асуултын тоо</span>
            <input v-model.number="data.as" type="number" min="0" placeholder="20" />
          </label>

          <label class="field">
            <span>Нэг асуултын сонголт</span>
            <input v-model.number="data.har" type="number" min="0" max="5" placeholder="4" />
          </label>

          <label v-if="classOptions.length" class="field">
            <span>Анги сонгох</span>
            <select v-model="selectedClass">
              <option value="">Анги сонгоно уу</option>
              <option v-for="className in classOptions" :key="className" :value="className">
                {{ className }}
              </option>
            </select>
          </label>
        </div>

        <div class="summary-card">
          <div>
            <span class="summary-label">Бөглөсөн хариулт</span>
            <strong>{{ answeredCount }}/{{ data.as || 0 }}</strong>
          </div>
          <div>
            <span class="summary-label">Сонгосон анги</span>
            <strong>{{ selectedClass || 'Сонгогдоогүй' }}</strong>
          </div>
          <div>
            <span class="summary-label">Үүсгэхэд бэлэн эсэх</span>
            <strong>{{ canSubmit ? 'Тийм' : 'Үгүй' }}</strong>
          </div>
        </div>

        <p v-if="selectedClass" class="selection-note">
          {{ selectedClass }} ангийг сонгоход тухайн ангийн бүх сурагч шалгалтад автоматаар орно.
        </p>

        <button class="submit-button" :disabled="!canSubmit || isSubmitting" @click="submit">
          {{ isSubmitting ? 'Үүсгэж байна...' : 'Шалгалтын хуудас үүсгэх' }}
        </button>
        <button
          v-if="resultImage.length"
          class="download-all-button"
          :disabled="isDownloading"
          @click="downloadAllMaterials"
        >
          {{ isDownloading ? 'Татаж байна...' : 'Бүх хүүхдийн материалыг татах' }}
        </button>
      </aside>

      <main class="main-column">
        <article class="table-card">
          <div class="section-heading section-heading-row">
            <div>
              <h2>Зөв хариултын хүснэгт</h2>
              <p>Асуулт бүрийн зөв хувилбарыг сонгоно уу.</p>
            </div>
            <div class="badge">{{ answeredCount }} бөглөгдсөн</div>
          </div>

          <div v-if="data.as > 0 && data.har > 0" class="answer-grid">
            <div v-for="aindex in data.as" :key="aindex" class="answer-row">
              <div class="question-pill">Q{{ aindex }}</div>
              <label v-for="hindex in data.har" :key="hindex" class="choice-chip">
                <input
                  v-model="shogloom[aindex - 1]"
                  type="radio"
                  :name="'question-' + (aindex - 1)"
                  :value="hindex"
                />
                <span>{{ letters[hindex] }}</span>
              </label>
            </div>
          </div>

          <div v-else class="empty-state">
            <h3>Эхлээд шалгалтын бүтэц оруулна уу</h3>
            <p>Асуултын тоо болон сонголтын тоогоо оруулсны дараа энд зөв хариултын хүснэгт гарна.</p>
          </div>
        </article>

        <article class="table-card">
          <div class="section-heading section-heading-row">
            <div>
              <h2>Шалгалтад оролцох сурагчид</h2>
              <p>Сонгосон ангийн сурагчид доор харагдана. Хэрэв хүсвэл гараар нэмэх, хасах боломжтой.</p>
            </div>
            <div class="badge">{{ selectedStudents.length }} сонгогдсон</div>
          </div>

          <div v-if="filteredStudents.length" class="student-list">
            <label v-for="student in filteredStudents" :key="student._id" class="student-item">
              <div class="student-main">
                <input v-model="selectedStudents" type="checkbox" :value="student._id" />
                <div>
                  <strong>{{ student.name }}</strong>
                  <p>{{ student.class }}</p>
                </div>
              </div>
              <span class="class-pill">{{ student.class }}</span>
            </label>
          </div>

          <div v-else class="empty-state compact">
            <h3>Сурагч олдсонгүй</h3>
            <p>
              {{ selectedClass ? 'Сонгосон ангид сурагч бүртгэгдээгүй байна.' : 'Эхлээд анги сонгох эсвэл сурагч бүртгэсний дараа энд жагсаалт гарна.' }}
            </p>
          </div>
        </article>

        <article class="table-card preview-card">
          <div class="section-heading section-heading-row">
            <div>
              <h2>Үүсгэсэн загварууд</h2>
              <p>Шалгалтын зураг амжилттай үүссэний дараа энд урьдчилж харагдана.</p>
            </div>
            <div class="badge">{{ resultImage.length }} файл</div>
          </div>

          <div v-if="resultImage.length" class="preview-grid">
            <div v-for="(image, index) in resultImage" :key="index" class="preview-frame">
              <img :src="'data:image/png;base64,' + image.image" :alt="`Generated exam preview ${index + 1}`" />
            </div>
          </div>

          <div v-else class="empty-state compact">
            <h3>Одоогоор загвар алга</h3>
            <p>Шалгалтын хуудас үүсгэсний дараа зургууд энд харагдана.</p>
          </div>
        </article>
      </main>
    </section>
  </div>
</template>

<style scoped>
.exam-page {
  --page-bg: linear-gradient(135deg, #f4ede4 0%, #edf6ff 48%, #eef9f3 100%);
  --card-bg: rgba(255, 255, 255, 0.84);
  --card-border: rgba(28, 39, 54, 0.08);
  --text-main: #1d2935;
  --text-soft: #66768a;
  --accent: #0f766e;
  --accent-soft: rgba(15, 118, 110, 0.12);
  --warm: #c56b2d;
  --warm-soft: rgba(197, 107, 45, 0.12);
  --shadow-soft: 0 24px 54px rgba(25, 40, 52, 0.09);
  min-height: 100%;
  padding: 28px;
  background:
    radial-gradient(circle at top left, rgba(197, 107, 45, 0.1), transparent 28%),
    radial-gradient(circle at bottom right, rgba(15, 118, 110, 0.12), transparent 26%),
    var(--page-bg);
  color: var(--text-main);
}

.hero-card,
.sidebar-card,
.table-card {
  border: 1px solid var(--card-border);
  border-radius: 28px;
  background: var(--card-bg);
  backdrop-filter: blur(16px);
  box-shadow: var(--shadow-soft);
}

.hero-card {
  display: flex;
  justify-content: space-between;
  gap: 24px;
  padding: 28px;
  margin-bottom: 24px;
}

.hero-copy {
  max-width: 640px;
}

.eyebrow {
  display: inline-flex;
  margin-bottom: 12px;
  padding: 7px 12px;
  border-radius: 999px;
  background: rgba(197, 107, 45, 0.1);
  color: var(--warm);
  font-size: 12px;
  font-weight: 800;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.hero-copy h1 {
  margin: 0 0 12px;
  font-size: clamp(2rem, 4vw, 3.4rem);
  line-height: 1.02;
  font-weight: 900;
  letter-spacing: -0.04em;
}

.hero-text,
.section-heading p,
.summary-label,
.badge,
.student-item p,
.empty-state p,
.selection-note {
  color: var(--text-soft);
}

.hero-text,
.section-heading p,
.student-item p,
.empty-state p,
.selection-note {
  margin: 0;
}

.hero-stats {
  display: grid;
  grid-template-columns: repeat(3, minmax(120px, 1fr));
  gap: 14px;
  min-width: min(100%, 430px);
  align-self: center;
}

.stat-card {
  padding: 18px;
  border-radius: 22px;
  border: 1px solid rgba(197, 107, 45, 0.12);
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.95), rgba(252, 246, 240, 0.88));
}

.stat-label {
  display: block;
  margin-bottom: 8px;
  font-size: 0.9rem;
}

.stat-value {
  font-size: 2rem;
  line-height: 1;
  font-weight: 900;
  color: var(--warm);
}

.stat-value.accent {
  color: var(--accent);
}

.content-grid {
  display: grid;
  grid-template-columns: minmax(300px, 360px) minmax(0, 1fr);
  gap: 24px;
}

.sidebar-card,
.table-card {
  padding: 24px;
}

.main-column {
  display: grid;
  gap: 24px;
}

.section-heading {
  margin-bottom: 20px;
}

.section-heading h2 {
  margin: 0 0 6px;
  font-size: 1.35rem;
  font-weight: 850;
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
  background: rgba(29, 41, 53, 0.05);
  font-size: 0.9rem;
}

.form-fields {
  display: grid;
  gap: 16px;
}

.field {
  display: grid;
  gap: 8px;
}

.field span {
  font-size: 0.92rem;
  font-weight: 700;
}

.field input,
.field select {
  width: 100%;
  padding: 14px 16px;
  border: 1px solid rgba(29, 41, 53, 0.12);
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.94);
  color: var(--text-main);
  font-size: 0.98rem;
  appearance: none;
  transition:
    border-color 0.2s ease,
    box-shadow 0.2s ease,
    transform 0.2s ease;
}

.field input:focus,
.field select:focus {
  outline: none;
  border-color: rgba(15, 118, 110, 0.35);
  box-shadow: 0 0 0 4px rgba(15, 118, 110, 0.1);
  transform: translateY(-1px);
}

.summary-card {
  display: grid;
  gap: 12px;
  margin: 20px 0 16px;
  padding: 16px;
  border-radius: 20px;
  background: linear-gradient(135deg, rgba(197, 107, 45, 0.08), rgba(15, 118, 110, 0.08));
}

.summary-card strong {
  display: block;
  margin-top: 4px;
  font-size: 1rem;
}

.selection-note {
  margin-bottom: 16px;
  font-size: 0.92rem;
}

.submit-button {
  width: 100%;
  border: 0;
  border-radius: 18px;
  padding: 15px 18px;
  background: linear-gradient(135deg, var(--accent) 0%, #0ea5e9 100%);
  color: white;
  font-size: 1rem;
  font-weight: 850;
  cursor: pointer;
  box-shadow: 0 18px 30px rgba(14, 165, 233, 0.2);
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease,
    opacity 0.2s ease;
}

.submit-button:hover:not(:disabled) {
  transform: translateY(-2px);
}

.submit-button:disabled {
  cursor: not-allowed;
  opacity: 0.7;
  box-shadow: none;
}

.download-all-button {
  width: 100%;
  margin-top: 12px;
  border: 0;
  border-radius: 18px;
  padding: 15px 18px;
  background: linear-gradient(135deg, var(--warm) 0%, #f59e0b 100%);
  color: white;
  font-size: 0.98rem;
  font-weight: 850;
  cursor: pointer;
  box-shadow: 0 18px 30px rgba(245, 158, 11, 0.22);
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease,
    opacity 0.2s ease;
}

.download-all-button:hover:not(:disabled) {
  transform: translateY(-2px);
}

.download-all-button:disabled {
  cursor: not-allowed;
  opacity: 0.7;
  box-shadow: none;
}

.answer-grid {
  display: grid;
  gap: 12px;
}

.answer-row {
  display: grid;
  grid-template-columns: minmax(68px, auto) repeat(auto-fit, minmax(58px, 1fr));
  gap: 10px;
  align-items: center;
  padding: 14px;
  border-radius: 20px;
  border: 1px solid rgba(29, 41, 53, 0.08);
  background: rgba(255, 255, 255, 0.78);
}

.question-pill {
  display: inline-flex;
  justify-content: center;
  align-items: center;
  min-height: 46px;
  padding: 0 14px;
  border-radius: 14px;
  background: rgba(29, 41, 53, 0.05);
  font-weight: 800;
}

.choice-chip {
  position: relative;
  display: inline-flex;
  justify-content: center;
  align-items: center;
  min-height: 46px;
  border-radius: 14px;
  border: 1px solid rgba(29, 41, 53, 0.1);
  background: white;
  cursor: pointer;
  transition:
    transform 0.18s ease,
    border-color 0.18s ease,
    box-shadow 0.18s ease,
    background-color 0.18s ease;
}

.choice-chip:hover {
  transform: translateY(-1px);
  border-color: rgba(197, 107, 45, 0.28);
}

.choice-chip input {
  position: absolute;
  inset: 0;
  opacity: 0;
  cursor: pointer;
}

.choice-chip span {
  font-weight: 800;
}

.choice-chip:has(input:checked) {
  border-color: rgba(15, 118, 110, 0.35);
  background: linear-gradient(135deg, rgba(15, 118, 110, 0.1), rgba(197, 107, 45, 0.1));
  box-shadow: 0 0 0 4px rgba(15, 118, 110, 0.08);
}

.student-list {
  display: grid;
  gap: 12px;
  max-height: 420px;
  overflow: auto;
  padding-right: 4px;
}

.student-item {
  display: flex;
  justify-content: space-between;
  gap: 16px;
  align-items: center;
  padding: 14px 16px;
  border-radius: 18px;
  border: 1px solid rgba(29, 41, 53, 0.08);
  background: rgba(255, 255, 255, 0.78);
  cursor: pointer;
  transition:
    transform 0.18s ease,
    border-color 0.18s ease,
    background-color 0.18s ease;
}

.student-item:hover {
  transform: translateY(-1px);
  border-color: rgba(15, 118, 110, 0.24);
  background: rgba(244, 252, 250, 0.92);
}

.student-main {
  display: flex;
  align-items: center;
  gap: 12px;
}

.student-main input {
  width: 18px;
  height: 18px;
  accent-color: var(--accent);
}

.student-main strong {
  display: block;
  margin-bottom: 2px;
}

.student-main p {
  font-size: 0.92rem;
}

.class-pill {
  display: inline-flex;
  align-items: center;
  padding: 6px 10px;
  border-radius: 999px;
  background: var(--accent-soft);
  color: var(--accent);
  font-size: 0.84rem;
  font-weight: 800;
}

.preview-card {
  min-height: 320px;
}

.preview-grid {
  display: grid;
  gap: 16px;
}

.preview-frame {
  padding: 14px;
  border-radius: 22px;
  border: 1px solid rgba(29, 41, 53, 0.08);
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.98), rgba(245, 247, 250, 0.9));
}

.preview-frame img {
  display: block;
  width: 100%;
  border-radius: 14px;
  box-shadow: 0 16px 28px rgba(29, 41, 53, 0.12);
}

.empty-state {
  display: grid;
  place-items: center;
  min-height: 240px;
  padding: 24px;
  text-align: center;
  border: 1px dashed rgba(29, 41, 53, 0.14);
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.65);
}

.empty-state.compact {
  min-height: 180px;
}

.empty-state h3 {
  margin: 0 0 8px;
  font-size: 1.15rem;
  font-weight: 850;
}

@media (max-width: 1080px) {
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

@media (max-width: 720px) {
  .exam-page {
    padding: 16px;
  }

  .hero-card,
  .sidebar-card,
  .table-card {
    padding: 18px;
    border-radius: 22px;
  }

  .hero-stats {
    grid-template-columns: 1fr;
  }

  .section-heading-row,
  .student-item {
    flex-direction: column;
    align-items: stretch;
  }

  .answer-row {
    grid-template-columns: 1fr repeat(auto-fit, minmax(52px, 1fr));
  }
}
</style>
