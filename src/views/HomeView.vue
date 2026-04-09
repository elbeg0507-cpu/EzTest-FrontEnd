<script setup lang="ts">
import axios from 'axios'
import { computed, onMounted, reactive, ref } from 'vue'

interface ExamModel {
  _id: string
  name: string
  modelResult: number[]
  questionNumber: number
  answerNumber: number
}

interface Student {
  name: string
}

interface ExamResult {
  student: Student
  analysis: number[]
}

const letters = ' ABCDEFGHIJKLMNOPQRSTUVWXYZ'.split('')

const examModels = reactive<ExamModel[]>([])
const examResults = reactive<ExamResult[]>([])
const selectedExamModel = ref<ExamModel | null>(null)

const selectedModelId = computed(() => selectedExamModel.value?._id ?? '')
const studentCount = computed(() => examResults.length)
const questionCount = computed(() => selectedExamModel.value?.questionNumber ?? 0)

const averagePercent = computed(() => {
  if (!tableData.value.length) return 0
  const total = tableData.value.reduce((sum, result) => sum + result.percent, 0)
  return Math.round((total / tableData.value.length) * 10) / 10
})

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

async function getExamResult(modelId: string) {
  try {
    examResults.length = 0
    const response = await axios.post('http://localhost:4000/api/examResult/getAll', {
      examModelId: modelId,
    })
    if (response.status === 200) {
      Object.assign(examResults, response.data)
    }
  } catch (error) {
    console.error('Error fetching exam results:', error)
  }
}

const selectModel = async (modelId: string) => {
  selectedExamModel.value = examModels.find((model) => model._id === modelId) || null
  if (!selectedExamModel.value) {
    return
  }
  await getExamResult(selectedExamModel.value._id)
  localStorage.setItem('examResult-ModelId', modelId)
}

const tableData = computed(() => {
  if (!selectedExamModel.value) return []

  return examResults.map((result) => {
    const analysis = result.analysis.map((answer: number, index: number) => {
      const correctAnswer = selectedExamModel.value?.modelResult[index]
      return {
        answer,
        isCorrect: answer === correctAnswer,
      }
    })

    const correctCount = analysis.filter((item) => item.isCorrect).length
    const percent = analysis.length ? Number(((correctCount / analysis.length) * 100).toFixed(1)) : 0

    return {
      student: result.student,
      analysis,
      correctCount,
      percent,
    }
  })
})

onMounted(async () => {
  await getAllExamModel()
  await selectModel(localStorage.getItem('examResult-ModelId') || '')
})
</script>

<template>
  <div class="analysis-page">
    <section class="hero-card">
      <div class="hero-copy">
        <p class="eyebrow">Шалгалтын анализ</p>
        <h1>Сурагчдын шалгалтын дүнг загвар тус бүрээр нь харьцуулж хар</h1>
        <p class="hero-text">
          Зүүн талаас шалгалтын загвараа сонгоод, сурагч бүрийн хариулт, зөв эсэх, хувь
          гүйцэтгэлийг хүснэгтээр харна уу.
        </p>
      </div>

      <div class="hero-stats">
        <div class="stat-card">
          <span class="stat-label">Нийт загвар</span>
          <strong class="stat-value">{{ examModels.length }}</strong>
        </div>
        <div class="stat-card">
          <span class="stat-label">Сурагч</span>
          <strong class="stat-value">{{ studentCount }}</strong>
        </div>
        <div class="stat-card">
          <span class="stat-label">Дундаж хувь</span>
          <strong class="stat-value accent">{{ averagePercent }}%</strong>
        </div>
      </div>
    </section>

    <section class="content-grid">
      <aside class="sidebar-card">
        <div class="section-heading">
          <h2>Шалгалтын загварууд</h2>
          <p>Доорх жагсаалтаас харахыг хүссэн шалгалтын загвараа сонгоно уу.</p>
        </div>

        <div v-if="examModels.length" class="model-list">
          <button
            v-for="examModel in examModels"
            :key="examModel._id"
            type="button"
            class="model-item"
            :class="{ active: selectedModelId === examModel._id }"
            @click="selectModel(examModel._id)"
          >
            <div>
              <strong>{{ examModel.name }}</strong>
              <p>{{ examModel.questionNumber }} асуулт, {{ examModel.answerNumber }} сонголт</p>
            </div>
            <span class="state-pill">
              {{ selectedModelId === examModel._id ? 'Идэвхтэй' : 'Сонгох' }}
            </span>
          </button>
        </div>

        <div v-else class="empty-state compact">
          <h3>Загвар алга байна</h3>
          <p>Эхлээд шалгалтын загвар үүсгэсний дараа эндээс анализ харна уу.</p>
        </div>

        <div class="summary-card">
          <div>
            <span class="summary-label">Сонгосон шалгалт</span>
            <strong>{{ selectedExamModel?.name || 'Сонгогдоогүй' }}</strong>
          </div>
          <div>
            <span class="summary-label">Асуултын тоо</span>
            <strong>{{ questionCount }}</strong>
          </div>
        </div>
      </aside>

      <main class="table-card">
        <div class="section-heading section-heading-row">
          <div>
            <h2>Дүнгийн хүснэгт</h2>
            <p>Сурагч бүрийн хариулт болон зөв хариулттай таарч байгаа эсэхийг эндээс харна уу.</p>
          </div>
          <div class="badge">{{ tableData.length }} мөр</div>
        </div>

        <div v-if="selectedExamModel && tableData.length" class="table-wrapper">
          <table>
            <thead>
              <tr>
                <th>Сурагчийн нэр</th>
                <th v-for="(value, index) in selectedExamModel.modelResult" :key="`${value}-${index}`">
                  {{ letters[value] }}
                </th>
                <th>Зөв</th>
                <th>Хувь</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(result, rindex) in tableData" :key="rindex">
                <td class="student-name">{{ result.student.name }}</td>
                <td
                  v-for="(answer, aindex) in result.analysis"
                  :key="aindex"
                  :class="answer.isCorrect ? 'is-correct-cell' : 'is-wrong-cell'"
                >
                  {{ letters[answer.answer] }}
                </td>
                <td>
                  <span class="score-pill">{{ result.correctCount }}/{{ result.analysis.length }}</span>
                </td>
                <td>
                  <span class="percent-pill">{{ result.percent }}%</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <div v-else class="empty-state">
          <h3>Анализ хараахан бэлэн болоогүй байна</h3>
          <p>Шалгалтын загвар сонгоход тухайн загварын сурагчдын үр дүн энд хүснэгтээр гарна.</p>
        </div>
      </main>
    </section>
  </div>
</template>

<style scoped>
.analysis-page {
  --page-bg: linear-gradient(135deg, #f4ede4 0%, #edf6ff 48%, #eef9f3 100%);
  --card-bg: rgba(255, 255, 255, 0.84);
  --card-border: rgba(28, 39, 54, 0.08);
  --text-main: #1d2935;
  --text-soft: #66768a;
  --accent: #0f766e;
  --accent-soft: rgba(15, 118, 110, 0.12);
  --warm: #c56b2d;
  --warm-soft: rgba(197, 107, 45, 0.12);
  --danger: #b42318;
  --danger-soft: rgba(180, 35, 24, 0.12);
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
.model-item p,
.empty-state p {
  color: var(--text-soft);
}

.hero-text,
.section-heading p,
.model-item p,
.empty-state p {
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

.model-list {
  display: grid;
  gap: 12px;
}

.model-item {
  display: flex;
  justify-content: space-between;
  gap: 14px;
  width: 100%;
  padding: 16px;
  border: 1px solid rgba(29, 41, 53, 0.08);
  border-radius: 18px;
  background: rgba(255, 255, 255, 0.78);
  text-align: left;
  cursor: pointer;
  transition:
    transform 0.18s ease,
    border-color 0.18s ease,
    background-color 0.18s ease,
    box-shadow 0.18s ease;
}

.model-item:hover {
  transform: translateY(-1px);
  border-color: rgba(197, 107, 45, 0.24);
}

.model-item.active {
  border-color: rgba(15, 118, 110, 0.34);
  background: linear-gradient(135deg, rgba(15, 118, 110, 0.08), rgba(197, 107, 45, 0.08));
  box-shadow: 0 0 0 4px rgba(15, 118, 110, 0.07);
}

.model-item strong {
  display: block;
  margin-bottom: 4px;
  font-size: 1rem;
}

.state-pill {
  display: inline-flex;
  align-items: center;
  height: fit-content;
  padding: 7px 10px;
  border-radius: 999px;
  background: rgba(29, 41, 53, 0.06);
  color: var(--text-main);
  font-size: 0.84rem;
  font-weight: 700;
}

.summary-card {
  display: grid;
  gap: 12px;
  margin-top: 20px;
  padding: 16px;
  border-radius: 20px;
  background: linear-gradient(135deg, rgba(197, 107, 45, 0.08), rgba(15, 118, 110, 0.08));
}

.summary-card strong {
  display: block;
  margin-top: 4px;
  font-size: 1rem;
}

.table-wrapper {
  overflow: auto;
  border-radius: 20px;
  border: 1px solid rgba(29, 41, 53, 0.08);
  background: rgba(255, 255, 255, 0.92);
}

table {
  width: 100%;
  min-width: 860px;
  border-collapse: collapse;
}

th,
td {
  padding: 16px 14px;
  text-align: center;
}

thead {
  background: rgba(29, 41, 53, 0.04);
}

th {
  font-size: 0.82rem;
  font-weight: 800;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--text-soft);
}

tbody tr + tr td {
  border-top: 1px solid rgba(29, 41, 53, 0.06);
}

tbody tr:hover {
  background: rgba(15, 118, 110, 0.04);
}

.student-name {
  text-align: left;
  font-weight: 800;
}

.is-correct-cell {
  background: rgba(15, 118, 110, 0.1);
  color: var(--accent);
  font-weight: 800;
}

.is-wrong-cell {
  background: rgba(180, 35, 24, 0.1);
  color: var(--danger);
  font-weight: 800;
}

.score-pill,
.percent-pill {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 68px;
  padding: 8px 12px;
  border-radius: 999px;
  font-size: 0.86rem;
  font-weight: 800;
}

.score-pill {
  background: var(--warm-soft);
  color: var(--warm);
}

.percent-pill {
  background: var(--accent-soft);
  color: var(--accent);
}

.empty-state {
  display: grid;
  place-items: center;
  min-height: 280px;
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
  .analysis-page {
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
  .model-item {
    flex-direction: column;
    align-items: stretch;
  }
}
</style>
