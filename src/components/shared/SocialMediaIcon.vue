<template>
  <a 
    href="#" 
    class="text-green-700 dark:text-green-400 text-2xl hover:scale-110 transition"
    :aria-label="`تابعنا على ${platform}`"
  >
    <i :class="iconClass"></i>
  </a>
</template>

<script>
export default {
  props: {
    platform: {
      type: String,
      required: true,
      validator: value => ['facebook', 'twitter', 'youtube', 'instagram'].includes(value)
    }
  },
  computed: {
    iconClass() {
      return {
        facebook: 'fab fa-facebook',
        twitter: 'fab fa-twitter',
        youtube: 'fab fa-youtube',
        instagram: 'fab fa-instagram'
      }[this.platform]
    }
  }
}
</script>