<script setup lang="ts">
const groups = [
  { name: '机械组', label: 'MECHANICAL', text: '机器人结构设计、加工与装配', path: 'M12 2 21 7V17L12 22 3 17V7Z M3 7 12 12 21 7 M12 12V22 M7.5 4.5 16.5 9.5' },
  { name: '电控组', label: 'CONTROL', text: '运动控制算法开发与整机调试', path: 'M2 12H6L9 3 15 21 18 12H22' },
  { name: '硬件组', label: 'HARDWARE', text: '电路设计、能源管理与整机布线', path: 'M5 5H19V19H5Z M9 9H15V15H9Z M9 2V5M15 2V5M9 19V22M15 19V22M2 9H5M2 15H5M19 9H22M19 15H22' },
  { name: '视觉组', label: 'VISION', text: '图像处理、自动瞄准与雷达感知', path: 'M3 9V3H9M15 3H21V9M21 15V21H15M9 21H3V15 M12 7a5 5 0 1 0 0 10a5 5 0 1 0 0-10Z M11 12H13' },
  { name: '运营组', label: 'MEDIA', text: '平台运营、影像创作与海报设计', path: 'M3 7H7L9 4H15L17 7H21V20H3Z M12 9a4 4 0 1 0 0 8a4 4 0 1 0 0-8Z' },
]
</script>

<template>
  <section class="divisions" aria-labelledby="divisions-title">
    <h2 id="divisions-title">战队组别 <small>TEAM DIVISIONS</small></h2>
    <div class="groups">
      <a v-for="group in groups" :key="group.name" :href="`/Sign_Up/group_introduction#${group.name}`">
        <svg viewBox="0 0 24 24" width="32" height="32" fill="none" stroke="currentColor" stroke-width="1.6" aria-hidden="true"><path :d="group.path" /></svg>
        <h3>{{ group.name }} <small>{{ group.label }}</small></h3>
        <p>{{ group.text }}</p>
      </a>
    </div>
  </section>
</template>

<style scoped>
.divisions { width: min(88%,1190px); margin: 38px auto 56px; }
h2,h3 { display: flex; align-items: center; gap: 12px; font-weight: 750; }
h2 { font-size: 24px; line-height: 1.5; margin-bottom: 20px; }
h2::before { content: ''; width: 8px; height: 22px; background: #ff7828; transform: skew(-15deg); }
h2::after { content: ''; flex: 1; height: 1px; background: var(--vp-c-divider); }
small { color: var(--vp-c-text-2); font: 12px monospace; letter-spacing: .08em; }
.groups { display: grid; grid-template-columns: repeat(5,1fr); gap: 12px; }
a { padding: 22px 18px; background: var(--vp-c-bg-soft); border-bottom: 2px solid var(--vp-c-divider); clip-path: polygon(0 0,calc(100% - 18px) 0,100% 18px,100% 100%,0 100%); }
a:is(:hover,:focus-visible) { border-color: var(--vp-c-brand-1); background: var(--vp-c-brand-soft); }
a::before { content: '↗'; float: right; color: var(--vp-c-text-2); }
svg { color: var(--vp-c-brand-1); }
h3 { font-size: 19px; margin: 16px 0 6px; flex-wrap: wrap; gap: 6px; }
p { font-size: 14px; color: var(--vp-c-text-2); text-wrap: balance; }
@media(max-width: 1100px) { .groups { grid-template-columns: repeat(auto-fit,minmax(215px,1fr)); } }
@media(max-width: 540px) {
  .divisions { margin: 26px auto; }
  svg { float: left; margin: 8px 16px 8px 0; }
  a { padding: 14px; }
  h3 { margin-top: 0; }
  p { font-size: 13px; }
}
</style>
