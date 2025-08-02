<template>
  <div class="text-right p-4 md:w-1/2">
    <ul class="space-y-2">
      <ContactItem icon="envelope" text="info@yemenwu.org" />
      <ContactItem icon="phone-square" text="00967-1-480489" />
      <ContactItem 
        icon="location-dot" 
        text="المكتب التنفيذي صنعاء - التحرير خلف البنك المركزي" 
      />
      <ContactItem icon="inbox" text="صندوق بريد: 3541" />
    </ul>
  </div>
</template>

<script>
import ContactItem from './ContactItem.vue'

export default {
  components: {
    ContactItem
  }
}
</script>