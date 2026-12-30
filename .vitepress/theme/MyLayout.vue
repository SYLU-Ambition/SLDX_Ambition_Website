<script setup>
import DefaultTheme from 'vitepress/theme';
import { watch } from 'vue';
import Giscus from '@giscus/vue';
import { useData, inBrowser } from 'vitepress';
import { NolebaseEnhancedReadabilitiesMenu } from '@nolebase/vitepress-plugin-enhanced-readabilities/client';
import EditOnGitHub from './components/EditOnGitHub.vue';
import ScrollProgress from './components/ScrollProgress.vue';
const { page, isDark } = useData();
const { Layout } = DefaultTheme;


watch(isDark, (dark) => {
  if (!inBrowser) return;

  const iframe = document
    .querySelector('giscus-widget')
    ?.shadowRoot?.querySelector('iframe');

  iframe?.contentWindow?.postMessage(
    { giscus: { setConfig: { theme: dark ? 'dark' : 'light' } } },
    'https://giscus.app'
  );
});

</script>


<template>
  <div> 
    <ScrollProgress />

<Layout>
<template #nav-bar-content-after>
<NolebaseEnhancedReadabilitiesMenu />
</template>
<template #doc-footer-before>
<EditOnGitHub />
</template>
<template #doc-after>
<div v-if="page.frontmatter.comment !== false" style="margin-top: 24px">
<Giscus
            :key="page.filePath"
            repo="SYLU-Ambition/SLDX_Ambition_Website"
            repo-id="R_kgDOOea3Bg"
            category="Announcements"
            category-id="DIC_kwDOOea3Bs4CpZV6"
            mapping="pathname"
            strict="0"
            reactions-enabled="1"
            emit-metadata="0"
            :theme="isDark ? 'dark' : 'light'"
            input-position="top"
            lang="zh-CN"
            loading="lazy"
            crossorigin="anonymous"
          />
        </div>
      </template>
    </Layout>
  </div>
</template>


<style>
.main iframe, main iframe
{
  display: block; 
  width: 100%;    
  max-width: 100%; 
  aspect-ratio: 16 / 9; 
  height: auto !important; 
  border: none; 
  margin-top: 20px; 
  margin-bottom: 20px;
}

th, td {
    white-space: nowrap !important;
    width: 1%;
}

.main img{
  display: block;
  margin: 0 auto;
}
</style>
