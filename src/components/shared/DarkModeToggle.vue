<template>
  <div class="mr-auto ml-12">
    <button @click="$emit('toggle')" class="text-white text-xl hover:text-yellow-300 transition">
      <i :class="darkMode ? 'fas fa-sun' : 'fas fa-moon'"></i>
    </button>
  </div>
</template>

<script>
export default {
  props: {
    darkMode: Boolean
  }
}
</script>