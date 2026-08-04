<template>
  
    <BaseCard></BaseCard>
  
</template>

<script>

import BaseCard from './components/card-component.vue'

export default {
  name: 'App',
  components: {
    BaseCard
  }
}
</script>

<style>
#app {
  padding: 100px;
  box-sizing: border-box;
  height: 100vh;
  width:100%;
  margin: 0px;
}
html, body {
  background: radial-gradient(rgba(2, 2, 4, 1) 0%, rgba(1, 31, 53, 1) 100%);
  height: 100%;
  width: 100%;
  margin: 0px;
}
</style>
