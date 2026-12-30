---
layout: page
title: 公众号文章存档
---

<script setup lang="ts">
import { computed, nextTick, onMounted, onUnmounted, shallowRef, useTemplateRef } from 'vue'
import { data } from './wechat.data.js'
import ArchiveFilters from '../.vitepress/theme/components/archive/ArchiveFilters.vue'
import ArchiveList, { type Article } from '../.vitepress/theme/components/archive/ArchiveList.vue'
import ArchivePagination from '../.vitepress/theme/components/archive/ArchivePagination.vue'

const { articles, years }: { articles: Article[], years: number[] } = data
const perPage = 50
const query = shallowRef('')
const year = shallowRef('')
const page = shallowRef(1)
const summary = useTemplateRef<HTMLElement>('summary')

const matches = computed(() => {
  const term = query.value.trim().toLowerCase()
  return articles.filter(article =>
    (!year.value || String(article.year) === year.value) &&
    (!term || article.title.toLowerCase().includes(term))
  )
})
const totalPages = computed(() => Math.max(1, Math.ceil(matches.value.length / perPage)))
const visible = computed(() => matches.value.slice((page.value - 1) * perPage, page.value * perPage))

function syncUrl(push = false) {
  const url = new URL(window.location.href)
  const params = { q: query.value, year: year.value, page: page.value > 1 ? String(page.value) : '' }
  for (const [key, value] of Object.entries(params)) {
    if (value) url.searchParams.set(key, value)
    else url.searchParams.delete(key)
  }
  if (url.href === window.location.href) return
  if (push) history.pushState({}, '', url)
  else history.replaceState(history.state, '', url)
}

function restore() {
  const params = new URLSearchParams(window.location.search)
  query.value = params.get('q') ?? ''
  const selected = params.get('year') ?? ''
  year.value = years.some(y => String(y) === selected) ? selected : ''
  const requested = Number(params.get('page'))
  page.value = Number.isInteger(requested) && requested > 0 ? Math.min(requested, totalPages.value) : 1
}

// Hydrate the static first page before applying the visitor's URL.
onMounted(() => {
  restore()
  syncUrl()
  window.addEventListener('popstate', restore)
})
onUnmounted(() => window.removeEventListener('popstate', restore))

function filter(title: string, selected: string) {
  query.value = title
  year.value = selected
  page.value = 1
  syncUrl()
}

async function goPage(target: number) {
  if (target === page.value || target < 1 || target > totalPages.value) return
  page.value = target
  syncUrl(true)
  await nextTick()
  summary.value?.focus({ preventScroll: true })
  summary.value?.scrollIntoView({ block: 'start' })
}
</script>

<div class="wx-archive">
<h1 class="wx-heading">公众号文章存档</h1>
<ArchiveFilters :years="years" :query="query" :year="year" @filter="filter" />
<p ref="summary" class="wx-subtitle" role="status" aria-atomic="true" tabindex="-1">
<span v-if="!articles.length">暂无文章</span>
<span v-else-if="!matches.length">没有符合条件的文章，请更换关键词或重置筛选。</span>
<span v-else>共 {{ matches.length }} 篇文章 · 第 {{ page }} / {{ totalPages }} 页</span>
</p>
<ArchiveList :articles="visible" />
<ArchivePagination v-if="totalPages > 1" :page="page" :total="totalPages" @change="goPage" />
</div>

<style scoped>
.wx-archive { max-width: 928px; margin: 0 auto; padding: 40px 24px 64px; }
.wx-heading { font-size: clamp(1.6rem, 4vw, 2rem); line-height: 1.3; font-weight: 750; margin-bottom: 24px; }
.wx-heading::before { content: ''; display: inline-block; width: 5px; height: .9em; margin-right: 12px; background: var(--vp-c-brand-1); }
.wx-subtitle { margin: 16px 0 20px; color: var(--vp-c-text-2); font-size: 14px; scroll-margin-top: calc(var(--vp-nav-height, 64px) + 16px); }
@media (max-width: 600px) {
  .wx-archive { padding: 24px 16px 40px; }
}
</style>
