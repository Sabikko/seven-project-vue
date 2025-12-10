<script setup>
import CardPrice from './CardPrice.vue'
</script>

<template>
  <ul class="price__list">
    <CardPrice title="– PRO –" price="20.000 ₽" desc="УМК по робототетхнике и программированию" />
    <CardPrice title="– ROBO –" price="15.000 ₽" desc="УМК по робототетхнике" />
    <CardPrice title="– PROG –" price="10.000 ₽" desc="УМК по программированию" />
  </ul>
</template>

<style scoped>
.price__list {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 40px;
  list-style: none;
}
</style>
