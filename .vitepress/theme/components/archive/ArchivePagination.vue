<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{ page: number, total: number }>()
const emit = defineEmits<{ change: [page: number] }>()
const pages = computed(() => {
  const { page, total } = props
  const items: (number | string)[] = []
  for (let n = 1; n <= total; n++) {
    if (total <= 7 || n === 1 || n === total || Math.abs(n - page) <= 1) items.push(n)
    else if (typeof items.at(-1) === 'number') items.push(`gap-${n}`)
  }
  return items
})
</script>

<template>
  <nav class="wx-pagination" aria-label="文章分页">
    <button class="wx-page-btn" type="button" :disabled="page === 1" @click="emit('change', page - 1)">上一页</button>
    <template v-for="n in pages" :key="n">
      <button v-if="typeof n === 'number'" class="wx-page-btn number" type="button" :aria-label="`第 ${n} 页`"
        :aria-current="n === page ? 'page' : undefined" @click="emit('change', n)">{{ n }}</button>
      <span v-else class="gap" aria-hidden="true">…</span>
    </template>
    <span class="compact">{{ page }} / {{ total }}</span>
    <button class="wx-page-btn" type="button" :disabled="page === total" @click="emit('change', page + 1)">下一页</button>
  </nav>
</template>

<style scoped>
.wx-pagination { display: flex; justify-content: center; align-items: center; flex-wrap: wrap; gap: 6px; font-size: 14px; }
.wx-page-btn { min-width: 42px; min-height: 44px; padding: 0 10px; border: 1px solid var(--vp-c-divider); border-radius: 4px; }
.wx-page-btn:hover:not(:disabled), .wx-page-btn[aria-current] { border-color: var(--vp-c-brand-1); background: var(--vp-c-brand-soft); }
.wx-page-btn[aria-current] { font-weight: 700; box-shadow: inset 0 -2px var(--vp-c-brand-1); }
.wx-page-btn:disabled { opacity: .45; cursor: not-allowed; }
.wx-page-btn:focus-visible { outline: 2px solid var(--vp-c-brand-1); outline-offset: 2px; }
.compact { display: none; }
@media (max-width: 600px) {
  .number, .gap { display: none; }
  .compact { display: inline; min-width: 80px; text-align: center; }
}
</style>
