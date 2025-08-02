<template>
  <section class="py-12">
    <SectionTitle>شركاء النجاح</SectionTitle>
    <div class="container mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8">
      <div 
        v-for="(partner, index) in partners" 
        :key="index" 
        class="h-40 p-5 mx-auto"
      >
        <img 
          :src="partner.image" 
          :alt="partner.name" 
          class="w-full h-full object-contain"
        >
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
      partners: [
        {
          name: 'FAO',
          image: require('@/assets/images/partners/FAO.webp')
        },
        {
          name: 'UNFPA',
          image: require('@/assets/images/partners/UNFPA.webp')
        },
        {
          name: 'UNICEF',
          image: require('@/assets/images/partners/UNICEF.webp')
        },
        {
          name: 'OXFAM',
          image: require('@/assets/images/partners/OXFAM.webp')
        }
      ]
    }
  }
}
</script>