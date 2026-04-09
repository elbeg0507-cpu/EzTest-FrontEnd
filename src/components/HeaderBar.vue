<script setup lang="ts">
const menuItems = [
  { name: 'Анализ', link: '/' },
  { name: 'Сурагч', link: '/student' },
  { name: 'Шалгалт үүсгэх', link: '/shalgalt' },
  { name: 'Зураг оруулах', link: '/upload' },
]
</script>

<template>
  <header class="header-shell">
    <div class="brand-block">
      <span class="brand-mark">EZ</span>
      <div class="brand-copy">
        <strong>EzTest</strong>
        <span>Шалгалтын удирдлагын самбар</span>
      </div>
    </div>

    <nav class="nav-links">
      <a v-for="item in menuItems" :key="item.link" :href="item.link" class="nav-link">
        {{ item.name }}
      </a>
    </nav>
  </header>
</template>

<style scoped>
.header-shell {
  --border: rgba(255, 255, 255, 0.14);
  --text-soft: rgba(255, 255, 255, 0.72);
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
  width: 100%;
  padding: 14px 24px;
  background: linear-gradient(135deg, #95511f 0%, #c56b2d 38%, #0f766e 100%);
  color: white;
  box-sizing: border-box;
  box-shadow: 0 10px 28px rgba(25, 40, 52, 0.16);
}

.brand-block {
  display: flex;
  align-items: center;
  gap: 12px;
}

.brand-mark {
  display: inline-flex;
  justify-content: center;
  align-items: center;
  width: 42px;
  height: 42px;
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.16);
  border: 1px solid var(--border);
  font-size: 0.95rem;
  font-weight: 900;
  letter-spacing: 0.08em;
}

.brand-copy {
  display: grid;
  gap: 2px;
}

.brand-copy strong {
  font-size: 1.05rem;
  line-height: 1;
}

.brand-copy span {
  font-size: 0.84rem;
  color: var(--text-soft);
}

.nav-links {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: 10px;
}

.nav-link {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 10px 14px;
  border-radius: 999px;
  border: 1px solid transparent;
  color: white;
  text-decoration: none;
  font-size: 0.95rem;
  font-weight: 800;
  transition:
    background-color 0.18s ease,
    border-color 0.18s ease,
    transform 0.18s ease;
}

.nav-link:hover {
  background: rgba(255, 255, 255, 0.12);
  border-color: var(--border);
  transform: translateY(-1px);
}

@media (max-width: 780px) {
  .header-shell {
    flex-direction: column;
    align-items: stretch;
    padding: 16px;
  }

  .brand-block {
    justify-content: center;
  }

  .brand-copy {
    text-align: center;
  }

  .nav-links {
    justify-content: center;
  }
}
</style>
