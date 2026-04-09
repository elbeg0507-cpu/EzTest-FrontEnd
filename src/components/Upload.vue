<script setup lang="ts">
import axios from 'axios'
import { computed, onMounted, reactive, ref } from 'vue'

interface FileI {
  raw: File
  preview: string | ArrayBuffer | null
  showDelete: boolean
}

interface ExamModel {
  _id: string
  name: string
}

const files = reactive<FileI[]>([])
const examModels = reactive<ExamModel[]>([])
const selectedExamModel = ref('')
const isUploading = ref(false)

const selectedExamName = computed(
  () => examModels.find((examModel) => examModel._id === selectedExamModel.value)?.name ?? 'Сонгогдоогүй',
)

const canUpload = computed(() => selectedExamModel.value.length > 0 && files.length > 0)
const totalFileSizeKb = computed(() =>
  Math.round(files.reduce((sum, file) => sum + file.raw.size, 0) / 1024),
)

function handleDrop(e: DragEvent) {
  if (!e.dataTransfer) return
  prepareFiles(Array.from(e.dataTransfer.files))
}

function handleFiles(e: Event) {
  const target = e.target as HTMLInputElement
  if (!target.files) return
  prepareFiles(Array.from(target.files))
  target.value = ''
}

function prepareFiles(fileList: File[]) {
  fileList.forEach((file) => {
    const reader = new FileReader()
    reader.onload = (e: ProgressEvent<FileReader>) => {
      files.push({
        raw: file,
        preview: e.target?.result ?? null,
        showDelete: false,
      })
    }
    reader.readAsDataURL(file)
  })
}

function removeFile(index: number) {
  files.splice(index, 1)
}

async function getAllExamModel() {
  try {
    const response = await axios.post('http://localhost:4000/api/examModel/getAll')
    if (response.status === 200) {
      Object.assign(examModels, response.data)
    }
  } catch (error) {
    console.error('Error fetching exam models:', error)
  }
}

async function upload() {
  if (!canUpload.value) return

  try {
    isUploading.value = true
    const images = files.map((file) => file.preview)
    const response = await axios.post('http://localhost:4000/api/examResult/upload', {
      examModelId: selectedExamModel.value,
      images,
    })
    if (response.status === 200) {
      localStorage.setItem('examResult-ModelId', response.data.examModelId)
      window.location.href = '/'
    }
  } catch (error) {
    console.error('Error submitting files:', error)
  } finally {
    isUploading.value = false
  }
}

onMounted(async () => {
  await getAllExamModel()
})
</script>

<template>
  <div class="upload-page">
    <section class="upload-shell">
      <aside class="control-panel">
        <div class="panel-intro">
          <p class="eyebrow">Шалгалтын зураг</p>
          <h1>Зургаа оруулаад шалгалтын үр дүнгээ боловсруулах</h1>
          <p class="intro-text">
            Эхлээд шалгалтын загвараа сонгоод дараа нь нэг эсвэл хэд хэдэн хуудас зургаа оруулна
            уу.
          </p>
        </div>

        <div class="stats-grid">
          <div class="stat-box">
            <span>Нийт загвар</span>
            <strong>{{ examModels.length }}</strong>
          </div>
          <div class="stat-box">
            <span>Нэмсэн зураг</span>
            <strong>{{ files.length }}</strong>
          </div>
        </div>

        <div class="picker-card">
          <div class="section-heading">
            <h2>Загвар сонгох</h2>
            <p>Доорх жагсаалтаас тохирох шалгалтын загвараа идэвхжүүлнэ үү.</p>
          </div>

          <div v-if="examModels.length" class="model-list">
            <button
              v-for="examModel in examModels"
              :key="examModel._id"
              type="button"
              class="model-card"
              :class="{ active: selectedExamModel === examModel._id }"
              @click="selectedExamModel = examModel._id"
            >
              <strong>{{ examModel.name }}</strong>
              <span>{{ selectedExamModel === examModel._id ? 'Идэвхтэй' : 'Сонгох' }}</span>
            </button>
          </div>

          <div v-else class="empty-state compact">
            <h3>Загвар олдсонгүй</h3>
            <p>Эхлээд шалгалтын загвар үүсгэсний дараа эндээс сонгоно уу.</p>
          </div>
        </div>

        <div class="summary-card">
          <div class="summary-row">
            <span>Сонгосон загвар</span>
            <strong>{{ selectedExamName }}</strong>
          </div>
          <div class="summary-row">
            <span>Нийт хэмжээ</span>
            <strong>{{ totalFileSizeKb }} KB</strong>
          </div>
          <div class="summary-row">
            <span>Илгээхэд бэлэн эсэх</span>
            <strong>{{ canUpload ? 'Тийм' : 'Үгүй' }}</strong>
          </div>
        </div>

        <button class="submit-button" :disabled="!canUpload || isUploading" @click="upload">
          {{ isUploading ? 'Илгээж байна...' : 'Шалгалтын зураг илгээх' }}
        </button>
      </aside>

      <main class="workspace-panel">
        <section class="dropzone-card">
          <div class="section-heading section-heading-row">
            <div>
              <h2>Зураг оруулах</h2>
              <p>Файл чирж оруулах эсвэл төхөөрөмжөөсөө шууд сонгож болно.</p>
            </div>
            <div class="badge">{{ files.length }} файл</div>
          </div>

          <label class="dropzone" @dragover.prevent @drop.prevent="handleDrop">
            <input type="file" multiple accept="image/*" class="file-input" @change="handleFiles" />
            <div class="dropzone-copy">
              <div class="dropzone-mark">Скан</div>
              <h3>Зураг энд чирж тавина уу</h3>
              <p>эсвэл товшоод зураг, скан, фото файлаа сонгоно уу</p>
              <span class="select-chip">Файл сонгох</span>
            </div>
          </label>
        </section>

        <section class="gallery-card">
          <div class="section-heading section-heading-row">
            <div>
              <h2>Урьдчилан харах</h2>
              <p>Илгээхээс өмнө нэмсэн зургуудаа шалгаж, шаардлагагүйг устгаж болно.</p>
            </div>
            <div class="badge">{{ totalFileSizeKb }} KB</div>
          </div>

          <div v-if="files.length" class="gallery-grid">
            <article
              v-for="(file, index) in files"
              :key="`${file.raw.name}-${index}`"
              class="file-card"
              @mouseover="file.showDelete = true"
              @mouseleave="file.showDelete = false"
            >
              <img :src="typeof file.preview === 'string' ? file.preview : ''" :alt="file.raw.name" />
              <div class="file-copy">
                <strong>{{ file.raw.name }}</strong>
                <span>{{ Math.round(file.raw.size / 1024) }} KB</span>
              </div>
              <button
                v-if="file.showDelete"
                type="button"
                class="remove-button"
                @click="removeFile(index)"
              >
                Устгах
              </button>
            </article>
          </div>

          <div v-else class="empty-state">
            <h3>Зураг нэмэгдээгүй байна</h3>
            <p>Шалгалтын хуудсаа оруулсны дараа preview хэсэг энд харагдана.</p>
          </div>
        </section>
      </main>
    </section>
  </div>
</template>

<style scoped>
.upload-page {
  --bg-start: #f3efe7;
  --bg-mid: #eef6ff;
  --bg-end: #f1faf4;
  --surface: rgba(255, 255, 255, 0.84);
  --surface-strong: rgba(255, 255, 255, 0.96);
  --border: rgba(33, 47, 61, 0.08);
  --text-main: #1c2b36;
  --text-soft: #6a7888;
  --orange: #c9682d;
  --orange-deep: #944015;
  --teal: #0f766e;
  --teal-soft: rgba(15, 118, 110, 0.1);
  --shadow: 0 24px 48px rgba(27, 43, 54, 0.08);
  min-height: 100%;
  padding: 28px;
  background:
    radial-gradient(circle at top right, rgba(201, 104, 45, 0.12), transparent 24%),
    radial-gradient(circle at bottom left, rgba(15, 118, 110, 0.1), transparent 24%),
    linear-gradient(135deg, var(--bg-start) 0%, var(--bg-mid) 48%, var(--bg-end) 100%);
  color: var(--text-main);
}

.upload-shell {
  display: grid;
  grid-template-columns: minmax(320px, 380px) minmax(0, 1fr);
  gap: 24px;
}

.control-panel,
.dropzone-card,
.gallery-card {
  border: 1px solid var(--border);
  border-radius: 28px;
  background: var(--surface);
  backdrop-filter: blur(14px);
  box-shadow: var(--shadow);
}

.control-panel {
  display: grid;
  gap: 18px;
  align-content: start;
  padding: 24px;
}

.workspace-panel {
  display: grid;
  gap: 24px;
}

.dropzone-card,
.gallery-card {
  padding: 24px;
}

.eyebrow {
  display: inline-flex;
  margin-bottom: 12px;
  padding: 6px 12px;
  border-radius: 999px;
  background: rgba(148, 64, 21, 0.08);
  color: var(--orange-deep);
  font-size: 12px;
  font-weight: 800;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.panel-intro h1 {
  margin: 0 0 10px;
  font-size: clamp(2rem, 3.4vw, 3.1rem);
  line-height: 1.04;
  font-weight: 900;
  letter-spacing: -0.04em;
}

.intro-text,
.section-heading p,
.badge,
.file-copy span,
.empty-state p,
.summary-row span,
.model-card span,
.stat-box span {
  color: var(--text-soft);
}

.panel-intro p,
.section-heading p,
.empty-state p {
  margin: 0;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
}

.stat-box {
  padding: 16px;
  border-radius: 20px;
  border: 1px solid rgba(201, 104, 45, 0.12);
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.96), rgba(250, 245, 241, 0.88));
}

.stat-box strong {
  display: block;
  margin-top: 6px;
  font-size: 1.8rem;
  line-height: 1;
  color: var(--orange-deep);
}

.picker-card,
.summary-card {
  padding: 18px;
  border-radius: 22px;
  border: 1px solid var(--border);
  background: rgba(255, 255, 255, 0.7);
}

.section-heading {
  margin-bottom: 18px;
}

.section-heading h2 {
  margin: 0 0 6px;
  font-size: 1.3rem;
  font-weight: 850;
}

.section-heading-row {
  display: flex;
  justify-content: space-between;
  gap: 16px;
  align-items: flex-start;
}

.badge {
  flex-shrink: 0;
  padding: 8px 12px;
  border-radius: 999px;
  background: rgba(28, 43, 54, 0.05);
  font-size: 0.88rem;
}

.model-list {
  display: grid;
  gap: 12px;
}

.model-card {
  display: flex;
  flex-direction: column;
  gap: 6px;
  width: 100%;
  padding: 14px 16px;
  border: 1px solid rgba(28, 43, 54, 0.08);
  border-radius: 18px;
  background: var(--surface-strong);
  text-align: left;
  cursor: pointer;
  transition:
    transform 0.18s ease,
    border-color 0.18s ease,
    box-shadow 0.18s ease;
}

.model-card strong {
  font-size: 1rem;
}

.model-card:hover {
  transform: translateY(-1px);
  border-color: rgba(201, 104, 45, 0.28);
}

.model-card.active {
  border-color: rgba(15, 118, 110, 0.32);
  box-shadow: 0 0 0 4px rgba(15, 118, 110, 0.08);
  background: linear-gradient(135deg, rgba(15, 118, 110, 0.08), rgba(201, 104, 45, 0.08));
}

.summary-card {
  display: grid;
  gap: 12px;
  background: linear-gradient(135deg, rgba(201, 104, 45, 0.08), rgba(15, 118, 110, 0.08));
}

.summary-row strong {
  display: block;
  margin-top: 4px;
  font-size: 1rem;
}

.submit-button {
  border: 0;
  border-radius: 18px;
  padding: 15px 18px;
  background: linear-gradient(135deg, var(--orange) 0%, #da9340 55%, var(--teal) 100%);
  color: white;
  font-size: 1rem;
  font-weight: 850;
  cursor: pointer;
  box-shadow: 0 16px 28px rgba(148, 64, 21, 0.2);
  transition:
    transform 0.2s ease,
    opacity 0.2s ease;
}

.submit-button:hover:not(:disabled) {
  transform: translateY(-2px);
}

.submit-button:disabled {
  opacity: 0.65;
  cursor: not-allowed;
}

.dropzone {
  display: grid;
  place-items: center;
  min-height: 300px;
  border: 2px dashed rgba(201, 104, 45, 0.34);
  border-radius: 24px;
  background:
    linear-gradient(180deg, rgba(255, 255, 255, 0.9), rgba(255, 246, 239, 0.76)),
    rgba(255, 255, 255, 0.72);
  cursor: pointer;
  transition:
    transform 0.2s ease,
    border-color 0.2s ease,
    box-shadow 0.2s ease;
}

.dropzone:hover {
  transform: translateY(-2px);
  border-color: rgba(15, 118, 110, 0.34);
  box-shadow: 0 16px 28px rgba(27, 43, 54, 0.08);
}

.file-input {
  display: none;
}

.dropzone-copy {
  text-align: center;
}

.dropzone-mark {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 72px;
  height: 72px;
  margin-bottom: 16px;
  padding: 0 18px;
  border-radius: 22px;
  background: linear-gradient(135deg, rgba(201, 104, 45, 0.14), rgba(15, 118, 110, 0.14));
  color: var(--orange-deep);
  font-weight: 900;
}

.dropzone-copy h3 {
  margin: 0 0 8px;
  font-size: 1.3rem;
  font-weight: 850;
}

.dropzone-copy p {
  margin: 0 0 16px;
  color: var(--text-soft);
}

.select-chip {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 10px 16px;
  border-radius: 999px;
  background: rgba(28, 43, 54, 0.06);
  font-weight: 800;
}

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
  gap: 16px;
}

.file-card {
  position: relative;
  overflow: hidden;
  border: 1px solid rgba(28, 43, 54, 0.08);
  border-radius: 22px;
  background: rgba(255, 255, 255, 0.96);
  box-shadow: 0 14px 24px rgba(27, 43, 54, 0.08);
}

.file-card img {
  display: block;
  width: 100%;
  height: 190px;
  object-fit: cover;
}

.file-copy {
  display: grid;
  gap: 4px;
  padding: 14px;
}

.file-copy strong {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.remove-button {
  position: absolute;
  top: 10px;
  right: 10px;
  border: 0;
  border-radius: 999px;
  padding: 8px 12px;
  background: rgba(255, 255, 255, 0.96);
  color: #b42318;
  font-weight: 800;
  cursor: pointer;
  box-shadow: 0 8px 16px rgba(27, 43, 54, 0.14);
}

.empty-state {
  display: grid;
  place-items: center;
  min-height: 220px;
  padding: 24px;
  text-align: center;
  border: 1px dashed rgba(28, 43, 54, 0.14);
  border-radius: 22px;
  background: rgba(255, 255, 255, 0.62);
}

.empty-state.compact {
  min-height: 160px;
}

.empty-state h3 {
  margin: 0 0 8px;
  font-size: 1.1rem;
  font-weight: 850;
}

@media (max-width: 1080px) {
  .upload-shell {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 720px) {
  .upload-page {
    padding: 16px;
  }

  .control-panel,
  .dropzone-card,
  .gallery-card {
    padding: 18px;
    border-radius: 22px;
  }

  .stats-grid {
    grid-template-columns: 1fr;
  }

  .section-heading-row {
    flex-direction: column;
  }

  .gallery-grid {
    grid-template-columns: 1fr;
  }
}
</style>
