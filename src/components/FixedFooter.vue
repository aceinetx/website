<script setup lang="ts"></script>

<template>
  <footer>
    <p>aceinetx 2022-2026</p>
    &nbsp;
    <p>aceinetx@proton.me</p>
  </footer>
</template>

<style scoped>
footer {
  position: fixed;
  bottom: 0;
  left: 0;
  width: 100%;
  text-align: center;
  z-index: 1000;
  color: #505050;
}

footer * {
  display: inline-block;
}

@media (max-width: 512px) {
  footer {
    font-size: 80%;
  }
}
</style>
