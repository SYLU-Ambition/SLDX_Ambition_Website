<script setup lang="ts">
import { shallowRef } from 'vue'

const units = [
  { id: 'SB', name: '哨兵', label: 'SENTRY' },
  { id: 'YX', name: '英雄', label: 'HERO' },
  { id: 'BB', name: '步兵', label: 'INFANTRY' },
  { id: 'GC', name: '工程', label: 'ENGINEER' },
]
const active = shallowRef(units[0])
</script>

<template>
  <section class="bay" aria-label="26 赛季机器人展示">
    <div class="scope">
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
      <span>RM <b>/</b> 2026</span>
      <strong aria-live="polite">{{ active.label }}</strong>
      <img :key="active.id" :src="`/Ambition_Introduction/robot_photo/26${active.id}.png`"
           :alt="`26 赛季${active.name}机器人`" width="440" height="440" fetchpriority="high" />
    </div>
    <div class="selector" role="group" aria-label="切换兵种">
      <button v-for="unit in units" :key="unit.id" :aria-pressed="unit === active" @click="active = unit">{{ unit.name }}</button>
      <a href="/Ambition_Introduction/robot_photo#_26赛季">全部 ↗</a>
    </div>
  </section>
</template>

<style scoped>
.bay { width: min(100%,540px); justify-self: center; }
.scope { position: relative; aspect-ratio: 5/4; background: radial-gradient(circle,#cbd8df88,transparent 62%); }
svg { width: 100%; color: #98aaba; }
img { position: absolute; inset: 0; height: 100%; width: 100%; object-fit: contain; filter: drop-shadow(0 15px 10px #0009); }
span, strong { position: absolute; font: bold clamp(10px,1.1vw,14px) monospace; letter-spacing: .08em; }
span { left: 4%; top: 9%; }
strong { bottom: 9%; right: 4%; }
strong,b { color: var(--signal); }
.selector { display: flex; margin-top: 14px; justify-content: center; gap: 4px; }
button,a { flex: 1; max-width: 90px; padding: 10px 0; text-align: center; font-size: 14px; background: #0c121caa; border-bottom: 2px solid #677787; }
button[aria-pressed=true],button:hover,a:hover { color: #ff984e; border-color: var(--signal); background: #3a2924; }
@media(prefers-reduced-motion:no-preference) {
  img { animation: deploy .32s ease-out; }
  @keyframes deploy { from { opacity: .4; transform: translateY(-8px); } }
}
</style>
