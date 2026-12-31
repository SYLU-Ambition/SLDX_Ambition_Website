<script setup lang="ts">
import { computed, shallowRef } from 'vue'

const units = [
  { name: '哨兵', label: 'SENTRY', photos: ['19SB', '23SB', '24SB'] },
  { name: '英雄', label: 'HERO', photos: ['19YX', '23YX', '24YX'] },
  { name: '步兵', label: 'INFANTRY', photos: ['19BB', '23BB', '24BB'] },
  { name: '工程', label: 'ENGINEER', photos: ['19GC', '23GC', '24GC'] },
]
const active = shallowRef(units[0])
const index = shallowRef(0)
const photo = computed(() => active.value.photos[index.value])
const season = computed(() => photo.value.slice(0, 2))

function select(unit: typeof units[number]) {
  index.value = unit === active.value ? (index.value + 1) % unit.photos.length : 0
  active.value = unit
}
</script>

<template>
  <section class="bay" aria-label="历年机器人展示">
    <button type="button" class="scope" :aria-label="`查看下一台${active.name}机器人`" @click="select(active)">
      <svg viewBox="0 0 500 400" fill="none" stroke="currentColor" aria-hidden="true">
        <path d="M0 40V16H24 M476 16H500V40 M0 360V384H24 M476 384H500V360" stroke-width="4" />
        <path d="M0 200H500 M250 0V400" stroke-dasharray="3 6" opacity=".45" />
        <g transform="translate(250 200)">
          <circle r="184" stroke-dasharray="1 7" stroke-width="7" />
          <circle r="170" stroke="var(--signal)" stroke-width="3" stroke-dasharray="100 48 17 13" />
          <circle r="158" opacity=".4" />
          <circle r="142" stroke-width="26" stroke="#ffffff0b" />
          <path d="M-240 195l14 10-14 10M240 195l-14 10 14 10" transform="translate(0 -205)" stroke="var(--signal)" stroke-width="4" />
        </g>
      </svg>
      <img :key="photo" :src="`/Ambition_Introduction/robot_photo/${photo}.png`"
           :alt="`${season} 赛季${active.name}机器人`" width="440" height="440" fetchpriority="high" />
      <span aria-live="polite" aria-atomic="true">RM <b>/</b> 20{{ season }} · {{ index + 1 }}/{{ active.photos.length }}</span>
      <strong>{{ active.label }} · 下一台 ›</strong>
    </button>
    <div class="selector" role="group" aria-label="切换兵种">
      <button v-for="unit in units" :key="unit.label" :aria-pressed="unit === active" @click="select(unit)">{{ unit.name }}</button>
      <a :href="`/Ambition_Introduction/robot_photo#_${season}赛季`">全部 ↗</a>
    </div>
  </section>
</template>

<style scoped>
.bay { width: min(100%,540px); justify-self: center; }
.scope { display: block; width: 100%; position: relative; aspect-ratio: 5/4; background: radial-gradient(circle,#cbd8df88,transparent 62%); }
svg { width: 100%; color: #98aaba; }
img { position: absolute; inset: 0; height: 100%; width: 100%; object-fit: contain; filter: drop-shadow(0 15px 10px #0009); }
span, strong { position: absolute; font: bold clamp(10px,1.1vw,14px) monospace; letter-spacing: .08em; }
span { left: 4%; top: 9%; }
strong { bottom: 9%; right: 4%; }
strong,b { color: var(--signal); }
.selector { display: flex; margin-top: 14px; justify-content: center; gap: 4px; }
.selector button,a { flex: 1; max-width: 90px; padding: 10px 0; text-align: center; font-size: 14px; background: #0c121caa; border-bottom: 2px solid #677787; }
.selector button[aria-pressed=true],.selector button:hover,a:hover { color: #ff984e; border-color: var(--signal); background: #3a2924; }
@media(prefers-reduced-motion:no-preference) {
  img { animation: deploy .32s ease-out; }
  @keyframes deploy { from { opacity: .4; transform: translateY(-8px); } }
}
</style>
