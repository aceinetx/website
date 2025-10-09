<script setup lang="ts"></script>

<template>
  <h1 class=".jetbrains-mono">aceinetx</h1>
</template>

<style scoped>
h1 {
  position: relative;
  color: white;

  font-family: 'JetBrains Mono', monospace;
  font-optical-sizing: auto;
  font-weight: 400;
  font-style: normal;
}
h1::before {
  content: 'aceinetx';
  position: absolute;
  left: 0;
  top: 0;
  width: 100%;
  height: 100%;
  background: radial-gradient(
    circle at var(--x, -1000px) var(--y, -1000px),
    rgba(255, 132, 0, 1) 0%,
    transparent 100%
  );
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  color: white;
  pointer-events: none;
}
</style>

<script lang="ts">
export default {
  name: 'AceinetxLabel',
}

document.addEventListener('DOMContentLoaded', function () {
  const h1 = document.querySelector('h1')
  if (h1 == null) return

  document.addEventListener('mousemove', (e) => {
    const rect = h1.getBoundingClientRect()
    const x = e.clientX - rect.left
    const y = e.clientY - rect.top
    h1.style.setProperty('--x', `${x}px`)
    h1.style.setProperty('--y', `${y}px`)
  })
})
</script>
