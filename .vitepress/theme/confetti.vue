<script setup lang="ts">
import confetti from "canvas-confetti";
import { onMounted, onUnmounted } from "vue";

let frame: number;

onMounted(() => {
  frame = requestAnimationFrame(() => {
    confetti({
      particleCount: 100,
      spread: 170,
      origin: { y: 0.6 },
    });
  });
});

onUnmounted(() => {
  cancelAnimationFrame(frame);
  confetti.reset();
});
</script>

<template>
  <!-- 添加这个空的 template 可以消除 Vue 的警告 -->
</template>
