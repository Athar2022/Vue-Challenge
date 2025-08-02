<template>
  <section class="py-12 bg-gray-100 dark:bg-gray-800">
    <SectionTitle>اتحاد نساء اليمن بالأرقام</SectionTitle>
    <div class="container mx-auto px-4 grid grid-cols-1 md:grid-cols-3 gap-8">
      <div 
        v-for="(stat, index) in statistics" 
        :key="index" 
        class="bg-[url('@/assets/images/YWU2022-11-09-03-31-53-71513.jpg.webp')] bg-cover rounded-full w-64 h-64 mx-auto flex flex-col items-center justify-center relative"
      >
        <div class="absolute inset-0 bg-black bg-opacity-40 rounded-full"></div>
        <div class="z-10 text-white text-center">
          <i :class="stat.icon" class="text-xl"></i>
          <h3 class="text-xl my-2">{{ stat.value }}</h3>
          <p class="text-lg font-bold">{{ stat.label }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
import SectionTitle from './shared/SectionTitle.vue'

export default {
  components: {
    SectionTitle
  },
  data() {
    return {
      statistics: [
        {
          icon: 'far fa-file-lines',
          value: '100',
          label: 'مشروع'
        },
        {
          icon: 'fas fa-users',
          value: '1500',
          label: 'مستهدف'
        },
        {
          icon: 'far fa-file-lines',
          value: '100',
          label: 'مشروع'
        }
      ]
    }
  }
}
</script>