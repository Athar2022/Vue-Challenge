<template>
  <section class="py-12 bg-gray-100 dark:bg-gray-800">
    <SectionTitle>آخر الأخبار</SectionTitle>
    <div class="container mx-auto px-4 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
      <div v-for="(news, index) in newsItems" :key="index" 
           class="bg-white dark:bg-gray-700 pb-5 text-right w-full max-w-md h-[450px] shadow-md hover:shadow-xl transition relative">
        <img :src="news.image" :alt="news.title" class="w-full h-3/5 object-cover mb-5">
        <p class="text-lg font-medium px-2 mb-4">{{ news.title }}</p>
        <p class="px-2 mb-10"><i class="far fa-calendar mr-2"></i>{{ news.date }}</p>
        <a href="#" class="text-green-700 dark:text-green-400 font-medium px-2">عرض المزيد <i class="fas fa-chevron-left mr-1"></i></a>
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
      newsItems: [
        {
          image: '@/assets/images/news/news1.jpg',
          title: 'حماية المرأة المؤدي إلى تنمية المجتمع',
          date: '13 يوليو'
        },
        {
          image: '@/assets/images/news/news2.jpg',
          title: 'اختتام دورة تدريبية في مجال الخياطة لتمكين النساء اقتصادياً',
          date: '28 مايو'
        },
        {
          image: '@/assets/images/news/news3.jpg',
          title: 'بيان استنكار',
          date: '25 مايو'
        }
      ]
    }
  }
}
</script>