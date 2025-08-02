<template>
  <footer class="py-12 bg-gray-100 dark:bg-gray-800 text-center relative">
    <SectionTitle>شبكات التواصل الاجتماعي</SectionTitle>
    
    <div class="container mx-auto px-4">
      <h4 class="text-lg mb-4">تابعونا في:</h4>
      <div class="flex justify-center gap-4 mb-8">
        <SocialMediaIcon platform="facebook" />
        <SocialMediaIcon platform="twitter" />
        <SocialMediaIcon platform="youtube" />
        <SocialMediaIcon platform="instagram" />
      </div>
      
      <img 
        src="@/assets/images/footer-logo.png" 
        alt="Footer logo" 
        class="w-48 absolute top-8 right-4 p-2"
      >
      
      <div class="flex flex-col md:flex-row justify-between mt-16">
        <NewsletterForm />
        <ContactInfo />
      </div>
    </div>
    
    <hr class="my-6 border-gray-400">
    <p class="text-sm py-2">جميع الحقوق محفوظة &copy; 2025 اتحاد نساءاليمن</p>
  </footer>
</template>

<script>
import SectionTitle from './shared/SectionTitle.vue'
import SocialMediaIcon from './shared/SocialMediaIcon.vue'
import NewsletterForm from './shared/NewsletterForm.vue'
import ContactInfo from './shared/ContactInfo.vue'

export default {
  components: {
    SectionTitle,
    SocialMediaIcon,
    NewsletterForm,
    ContactInfo
  }
}
</script>