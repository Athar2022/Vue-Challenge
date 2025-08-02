<template>
  <div class="text-right p-4 md:w-1/2">
    <h4 class="text-lg font-medium mb-4">النشرة البريدية</h4>
    <form @submit.prevent="subscribe" class="flex flex-col md:flex-row gap-2">
      <input 
        type="email" 
        v-model="email"
        placeholder="البريد الالكتروني" 
        required 
        class="px-4 py-2 border border-gray-300 flex-grow dark:bg-gray-700 dark:border-gray-600"
      >
      <button 
        type="submit" 
        class="px-6 py-2 bg-green-700 dark:bg-green-400 text-white hover:font-bold hover:bg-gray-100 dark:hover:bg-gray-800 hover:border-2 hover:border-green-700 dark:hover:border-green-400 hover:text-green-700 dark:hover:text-green-400 transition"
      >
        اشتراك
      </button>
    </form>
  </div>
</template>

<script>
export default {
  data() {
    return {
      email: ''
    }
  },
  methods: {
    subscribe() {
      alert(`تم تسجيل البريد الإلكتروني: ${this.email}`)
      this.email = ''
    }
  }
}
</script>