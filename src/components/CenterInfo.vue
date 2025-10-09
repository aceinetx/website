<script setup lang="ts">
import AceinetxLabel from './AceinetxLabel.vue'
import SelfhostedLinks from './SelfhostedLinks.vue'
import SocialsLinks from './SocialsLinks.vue'
</script>

<template>
  <div id="center" class="noselect">
    <AceinetxLabel />
    <p>socials</p>
    <SocialsLinks />
    <p>i host</p>
    <SelfhostedLinks />
  </div>
</template>

<style scoped>
#center {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  text-align: center;
  font-size: 120%;
  z-index: 999;
}
</style>
