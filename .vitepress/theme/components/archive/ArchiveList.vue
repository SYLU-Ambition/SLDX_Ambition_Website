<script setup lang="ts">
import { computed } from 'vue'

export interface Article {
  dir: string
  title: string
  date: string
  year: number
  hasCover: boolean
  coverExt: string | null
  hasVideo: boolean
}

const props = defineProps<{ articles: Article[] }>()
const groups = computed(() => {
  const byYear = new Map<number, Article[]>()
  for (const article of props.articles) {
    if (!byYear.has(article.year)) byYear.set(article.year, [])
    byYear.get(article.year)!.push(article)
  }
  return Array.from(byYear).sort(([a], [b]) => b - a)
})
</script>

<template>
  <section v-for="[year, entries] in groups" :key="year" class="wx-year-group">
    <h2 class="wx-year-title">{{ year }} 年</h2>
    <ul class="wx-article-list">
      <li v-for="article in entries" :key="article.dir">
        <a class="wx-article-card" :href="`/wechat/articles/${article.dir}/index.html`" target="_blank" rel="noopener noreferrer">
          <img v-if="article.hasCover" class="wx-card-cover" :src="`/wechat/articles/${article.dir}/cover.${article.coverExt}`" alt="" width="96" height="64" loading="lazy" />
          <span class="wx-card-info">
            <span class="wx-card-title">{{ article.title }}</span>
            <span class="wx-card-meta">
              <time :datetime="article.date">{{ article.date }}</time>
              <span v-if="article.hasVideo" class="wx-video-badge">视频</span>
              <span class="visually-hidden">在新标签页打开</span>
            </span>
          </span>
        </a>
      </li>
    </ul>
  </section>
</template>

<style scoped>
.wx-year-group { margin-bottom: 32px; }
.wx-year-title { font-size: 20px; font-weight: 700; padding: 8px 0; border-bottom: 2px solid var(--vp-c-brand-1); }
.wx-article-list { list-style: none; margin: 0; padding: 0; }
.wx-article-card { display: flex; gap: 16px; align-items: center; padding: 14px 8px; border-bottom: 1px solid var(--vp-c-divider); color: var(--vp-c-text-1); text-decoration: none; }
.wx-article-card:hover { background: var(--vp-c-bg-soft); }
.wx-article-card:focus-visible { outline: 2px solid var(--vp-c-brand-1); }
.wx-card-cover { flex: none; width: 96px; height: 64px; border-radius: 3px; object-fit: cover; }
.wx-card-info { min-width: 0; }
.wx-card-title { font-weight: 600; line-height: 1.5; overflow-wrap: anywhere; }
.wx-card-meta { display: flex; gap: 10px; margin-top: 4px; font-size: 13px; color: var(--vp-c-text-2); font-variant-numeric: tabular-nums; }
.wx-video-badge { padding: 0 6px; background: var(--vp-c-brand-soft); color: var(--vp-c-text-1); }
.visually-hidden { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); }
@media (max-width: 600px) {
  .wx-article-card { gap: 12px; padding: 12px 0; font-size: 15px; }
  .wx-card-cover { width: 72px; height: 54px; }
}
</style>
