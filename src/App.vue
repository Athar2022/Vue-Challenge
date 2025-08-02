<template>
  <div class="min-h-screen font-tajawal rtl" :class="{ 'dark bg-gray-900 text-white': darkMode }">
    <Header :darkMode="darkMode" @toggle-dark-mode="toggleDarkMode" />
    
    <main>
      <NewsSection />
      <CampaignsSection />
      <StatisticsSection />
      <PartnersSection />
    </main>
    
    <Footer />
  </div>
</template>

<script>
import Header from './components/Header.vue'
import NewsSection from './components/NewsSection.vue'
import CampaignsSection from './components/CampaignsSection.vue'
import StatisticsSection from './components/StatisticsSection.vue'
import PartnersSection from './components/PartnersSection.vue'
import Footer from './components/Footer.vue'

export default {
  components: {
    Header,
    NewsSection,
    CampaignsSection,
    StatisticsSection,
    PartnersSection,
    Footer
  },
  data() {
    return {
      darkMode: false
    }
  },
  methods: {
    toggleDarkMode() {
      this.darkMode = !this.darkMode
    }
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Tajawal:wght@200;300;400;500;700;800;900&display=swap');

.font-tajawal {
  font-family: 'Tajawal', sans-serif;
}
</style>