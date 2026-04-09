<script setup lang="ts">
import { reactive, ref } from 'vue'

const showTable = ref(false)
const testHeaders = reactive([1, 2, 3, 4, 5, 6, 7, 8])
const people = reactive([
  {
    name: 'Бат',
    tests: [{ correct: true }, { correct: false }, { correct: true }, { correct: true }],
  },
  {
    name: 'Сараа',
    tests: [{ correct: false }, { correct: false }, { correct: true }, { correct: true }],
  },
  {
    name: 'Дөлгөөн',
    tests: [{ correct: true }, { correct: true }, { correct: true }, { correct: false }],
  },
  {
    name: 'Энхтүвшин',
    tests: [{ correct: false }, { correct: true }, { correct: false }, { correct: false }],
  },
])
</script>

<template>
  <div style="height: 100%">
    <div
      :style="{
        height: '100%',
        display: 'flex',
        justifyContent: 'center',
        alignContent: 'center',
        alignItems: 'center',
        margin: '20px',
      }"
    >
      <button
        @click="showTable = true"
        :style="{ padding: '10px 20px', fontSize: '16px', cursor: 'pointer' }"
      >
        Process
      </button>
    </div>

    <div v-if="showTable">
      <table :style="{ borderCollapse: 'collapse', width: '100%' }">
        <thead>
          <tr>
            <th class="cell">Нэр</th>
            <th v-for="(test, i) in testHeaders" :key="i" class="cell">Test {{ i + 1 }}</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(person, index) in people" :key="index">
            <td class="cell">{{ person.name }}</td>
            <td
              v-for="(result, i) in person.tests"
              :key="i"
              class="cell"
              :style="{ border: '2px solid', borderColor: result.correct ? 'green' : 'red' }"
            >
              {{ result.correct ? 'Зөв' : 'Буруу' }}
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<style>
.cell {
  border: 1px solid black;
  padding: 8px;
  text-align: center;
}
</style>
