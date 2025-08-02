<template>
  <li>
    <a href="#" class="text-lg hover:text-green-700 dark:hover:text-green-400 transition">
      <i :class="`fas fa-${icon} mr-2`"></i>{{ text }}
    </a>
  </li>
</template>

<script>
export default {
  props: {
    icon: {
      type: String,
      required: true
    },
    text: {
      type: String,
      required: true
    }
  }
}
</script>