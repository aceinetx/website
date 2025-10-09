<script setup lang="ts">
import CenterInfo from './components/CenterInfo.vue'
import ShellBackground from './components/ShellBackground.vue'
import FixedFooter from './components/FixedFooter.vue'
import './assets/google_sans_code.ttf'
</script>

<template>
  <CenterInfo />
  <ShellBackground />
  <FixedFooter />
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Google+Sans+Code:ital,wght@0,300..800;1,300..800&display=swap');
@import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:ital,wght@0,100..800;1,100..800&display=swap');

body {
  font-family: 'Google Sans Code', monospace;
  font-optical-sizing: auto;
  font-weight: 400;
  font-style: normal;
}
</style>
