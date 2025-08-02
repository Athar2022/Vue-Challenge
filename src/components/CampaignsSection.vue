<template>
  <section class="py-12">
    <SectionTitle>الحملات</SectionTitle>
    <div class="container mx-auto px-4 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
      <div 
        v-for="(campaign, index) in campaigns" 
        :key="index" 
        class="bg-white dark:bg-gray-700 pb-5 text-right w-full max-w-md h-[350px] shadow-md hover:shadow-xl transition relative"
      >
        <div class="absolute top-2 right-2 bg-green-700 dark:bg-green-400 text-white px-3 py-1 rounded">
          {{ campaign.day }}
        </div>
        <img 
          :src="campaign.image" 
          :alt="campaign.title" 
          class="w-full h-4/5 object-cover mb-5"
        >
        <p class="text-lg font-medium px-2">{{ campaign.title }}</p>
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
      campaigns: [
        {
          day: '16 يوم',
          image: require('@/assets/images/campaigns/camp1.jpg'),
          title: 'نساء ملهمات'
        },
        {
          day: '16 يوم',
          image: require('@/assets/images/campaigns/camp2.jpeg'),
          title: 'اتحاد نساء اليمن تعز يقيم عرضا مسرحيا توعويا'
        },
        {
          day: '16 يوم',
          image: require('@/assets/images/campaigns/camp3.png'),
          title: 'ماهو دورك لحماية المرأة وتوفير احتياجاتها؟'
        },
        {
          day: '16 يوم',
          image: require('@/assets/images/campaigns/camp4.jpg'),
          title: 'بيان حملة16يوما من النشاط لمناهضة العنف ضد المراة2022'
        },
        {
          day: 'كوفيد-19',
          image: require('@/assets/images/campaigns/camp5.jpeg'),
          title: 'تدبر الحمل أثناء جائحة كوفيد-19'
        },
        {
          day: 'كوفيد-19',
          image: require('@/assets/images/campaigns/camp6.jpeg'),
          title: 'ما تحتاج إلى معرفته قبل وأثناء وبعد تلقي لقاح كوفيد-19'
        }
      ]
    }
  }
}
</script>