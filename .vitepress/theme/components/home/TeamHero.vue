<script setup lang="ts">
import RobotBay from './RobotBay.vue'
</script>

<template>
  <section class="hangar" aria-labelledby="team-title">
    <div class="deck">
      <div class="identity">
        <div class="badge"><img src="/home/crest.png" width="46" height="46" alt="" />
          <span>沈阳理工大学<small>SHENYANG LIGONG UNIVERSITY</small></span>
        </div>
        <h1 id="team-title"><span>沈理电协</span>Ambition战队</h1>
        <p>梦以为剑，闯征四方！</p>
        <div class="actions">
          <a href="/contents">快速导航 <i aria-hidden="true">❯❯</i></a>
          <a href="/Sign_Up/sign_up_introduction">我要报名</a>
        </div>
      </div>
      <RobotBay />
    </div>
  </section>
</template>

<style scoped>
.hangar {
  --signal: #ff7828;
  position: relative;
  isolation: isolate;
  background: radial-gradient(ellipse at 74% 50%, #34404b, transparent 49%), linear-gradient(115deg,#090e15 35%,#17212d);
  color: #f6f8fa;
  border-bottom: 3px solid var(--signal);
}
.hangar::before, .hangar::after {
  content: ''; position: absolute; inset: 0; z-index: -1;
}
.hangar::before {
  background: linear-gradient(#adcfed0c 1px, transparent 1px), linear-gradient(90deg,#adcfed0c 1px,transparent 1px);
  background-size: 44px 44px;
}
.hangar::after {
  background: linear-gradient(115deg, transparent 52%, #ffffff06 52% 55%, transparent 55% 56%, #ffffff08 56% 75%, transparent 75%);
}
.deck {
  width: min(88%, 1190px); margin: auto; display: grid; grid-template-columns: 1fr 1fr;
  align-items: center; padding: 42px 0; gap: 3%;
}
.badge { display: flex; align-items: center; gap: 12px; font-size: 17px; letter-spacing: .14em; font-weight: 700; }
small { display: block; font: 11px/1.6 monospace; color: #abbacc; letter-spacing: .11em; }
h1 { margin: 32px 0 0; font-size: 32px; font-weight: 700; line-height: 40px; letter-spacing: -.4px; }
h1 span { display: block; color: var(--signal); }
@media (min-width: 640px) { h1 { font-size: 48px; line-height: 56px; } }
@media (min-width: 960px) { h1 { font-size: 56px; line-height: 64px; } }
p { color: #becbd8; font-size: 17px; margin: 12px 0 34px; letter-spacing: .22em; }
.actions { display: flex; gap: 14px; }
.actions a {
  padding: 13px 28px; text-align: center; font-weight: 700; color: white; background: #26313e;
  border: 1px solid #758294; clip-path: polygon(10px 0,100% 0,100% calc(100% - 10px),calc(100% - 10px) 100%,0 100%,0 10px);
}
.actions a:first-child { background: var(--signal); color: #131820; border-color: transparent; }
i { font: bold 13px sans-serif; margin-left: 16px; letter-spacing: -2px; }
.actions a:is(:hover,:focus-visible) { color: #131820; background: white; }
@media(max-width: 800px) {
  .deck { grid-template-columns: 100%; gap: 26px; padding: 32px 0 24px; text-align: center; }
  .badge, .actions { justify-content: center; }
  .badge { text-align: left; font-size: 14px; }
  .badge img { width: 38px; height: 38px; }
  h1 { margin-top: 18px; }
  p { margin: 6px 0 18px; font-size: 14px; }
  .actions a { padding: 10px 5vw; font-size: 14px; }
}
</style>
