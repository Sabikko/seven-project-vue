<script setup>
import CardCoach from './CardCoach.vue'

const emit = defineEmits(['openProfile']);

defineProps({
  items: Array
})

const openProfileCoach = (dataCoach) => {
  emit('openProfile', dataCoach);
}
</script>

<template>
  <ul class="coaches__list">
    <CardCoach v-for="item in items"
    :key="item.id"
    :coach="item"
    @open-profile="openProfileCoach"/>
  </ul>
</template>

<style scoped>
.coaches__list {
  display: flex;
  gap: 40px;
  list-style: none;
  margin-bottom: 60px;
  overflow-x: hidden;
  scrollbar-width: none;
  scroll-behavior: smooth;
}

.coaches__list::-webkit-scrollbar {
  display: none;
}
</style>
