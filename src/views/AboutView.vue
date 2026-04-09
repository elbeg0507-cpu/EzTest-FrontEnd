<script setup lang="ts">
import { reactive } from 'vue'
import Upload from '@/components/Upload.vue'
import App from '@/App.vue'
import Process from '@/components/Process.vue'
</script>
<template>
  <div class="grid-container">
    <div class="pos1">
      <Upload />
    </div>
    <div class="pos2">
      <Process />
    </div>
  </div>
</template>
<style scoped>
.grid-container {
  width: 100%;
  height: 100%;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1em;
  border: 1px solid blue;
  .pos1,
  .pos2 {
    border: 1px solid red;
  }
}
</style>
