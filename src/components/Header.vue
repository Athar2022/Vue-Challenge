<template>
  <header class="relative">
    <div class="bg-[url('images/YWU18-12-2022-880808.jpg.webp')] bg-cover bg-center brightness-40 h-screen"></div>
    <Navigation :darkMode="darkMode" @toggle-dark-mode="$emit('toggle-dark-mode')" />
  </header>
</template>

<script>
import Navigation from './Navigation.vue'

export default {
  components: {
    Navigation
  },
  props: {
    darkMode: Boolean
  }
}
</script>