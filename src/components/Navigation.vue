<template>
  <nav class="fixed top-0 w-full h-24 bg-black bg-opacity-20 z-50 flex items-center px-4">
    <img src="@/assets/images/logo.png" alt="Yemen Women Union logo" class="w-20 h-20 mx-4 ml-10">
    
    <button @click="toggleMenu" class="md:hidden text-white text-xl ml-4">
      <i class="fas fa-bars"></i>
    </button>
    
    <ul :class="{ 'hidden': !menuOpen, 'flex': menuOpen }" 
        class="md:flex md:items-center md:gap-6 md:mr-12 md:text-base font-bold">
      <li><a href="#" class="text-white px-4 py-2 hover:scale-110 transition">الرئيسية</a></li>
      <li><a href="pages/about.html" class="text-white px-4 py-2 hover:scale-110 transition">من نحن</a></li>
      <li><a href="pages/success-stories.html" class="text-white px-4 py-2 hover:scale-110 transition">قصص نجاح</a></li>
      <li><a href="pages/contact-us.html" class="text-white px-4 py-2 hover:scale-110 transition">اتصل بنا</a></li>
    </ul>
    
    <DarkModeToggle :darkMode="darkMode" @toggle="$emit('toggle-dark-mode')" />
  </nav>
</template>

<script>
import DarkModeToggle from './shared/DarkModeToggle.vue'

export default {
  components: {
    DarkModeToggle
  },
  props: {
    darkMode: Boolean
  },
  data() {
    return {
      menuOpen: false
    }
  },
  methods: {
    toggleMenu() {
      this.menuOpen = !this.menuOpen
    }
  }
}
</script>