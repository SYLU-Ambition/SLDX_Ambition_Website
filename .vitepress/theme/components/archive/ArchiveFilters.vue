<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{ years: number[], query: string, year: string }>()
const emit = defineEmits<{ filter: [title: string, year: string] }>()
const title = computed({
  get: () => props.query,
  set: (value: string) => emit('filter', value, props.year)
})
const selected = computed({
  get: () => props.year,
  set: (value: string) => emit('filter', props.query, value)
})
</script>

<template>
  <div class="filters" role="search" aria-label="筛选公众号文章">
    <input v-model="title" class="field search" type="search" placeholder="搜索文章标题" aria-label="搜索文章标题" />
    <select v-model="selected" class="field year" aria-label="发布年份">
      <option value="">全部年份</option>
      <option v-for="y in years" :key="y" :value="String(y)">{{ y }} 年</option>
    </select>
    <button class="field reset" type="button" @click="emit('filter', '', '')">重置筛选</button>
  </div>
</template>

<style scoped>
.filters { display: grid; grid-template-columns: 1fr auto auto; gap: 10px; }
.field { min-width: 0; height: 44px; padding: 0 14px; background: var(--vp-c-bg); color: var(--vp-c-text-1); border: 1px solid var(--vp-c-divider); border-radius: 4px; font-size: 16px; }
.year { appearance: auto; cursor: pointer; }
.reset { background: var(--vp-c-bg-soft); font-size: 14px; font-weight: 600; }
.field:hover { border-color: var(--vp-c-brand-1); }
.field:focus-visible { outline: 2px solid var(--vp-c-brand-1); outline-offset: 2px; }
@media (max-width: 600px) {
  .filters { grid-template-columns: 1fr auto; }
  .search { grid-column: 1 / -1; }
}
</style>
