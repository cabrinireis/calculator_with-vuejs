<template>
  <div id="app">
    <AppCalculator />
  </div>
</template>

<script>
import AppCalculator from './components/AppCalculator.vue'

export default {
  name: 'App',
  components: {
    AppCalculator
  }
}
</script>

<style lang="scss">
#app {
  min-height: 100vh;
}
</style>
