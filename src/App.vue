<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
import HeaderBar from './components/HeaderBar.vue'
import AboutView from './views/AboutView.vue'
</script>

<template>
  <div class="app-container">
    <div class="header">
      <HeaderBar />
    </div>
    <div class="body">
      <RouterView />
    </div>
  </div>
</template>
<style scoped>
.app-container {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  .header {
    width: 100%;
    height: auto;
    border: 1px solid rgb(255, 255, 255);
  }
  .body {
    width: 100%;
    flex-grow: 1;
    border: 1px solid rgb(255, 255, 255);
  }
}
</style>
