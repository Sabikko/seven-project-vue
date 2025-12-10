<script setup>

  const emit = defineEmits(['openProfile']);

  const props = defineProps({
    coach: Object
  }
);

const openProfileCoach = () => {
  emit('openProfile', props.coach);
};

</script>

<template>
  <li class="coaches__list-item">
    <article class="coaches__item-card">
      <div class="coaches__card-img-container">
        <img class="coaches__card-img" :src="coach.image" />
      </div>
      <div class="coaches__card-info-container">
        <p class="coaches__card-fullname">{{coach.fullname}}</p>
        <p class="coaches__card-post">{{ coach.post }}</p>
        <a @click="openProfileCoach"  class="coaches__card-link">Подробнее</a>
      </div>
    </article>
  </li>
</template>

<style scoped>

.coaches__list-item {
  width: calc((100% - 3 * 40px)/ 4);
  flex-shrink: 0;
}

.coaches__card-img-container {
  margin-bottom: 20px;
}

.coaches__card-img {
  border-radius: 20px;
}

.coaches__card-fullname {
  font-size: 24px;
  font-weight: var(--fw-accent-text);
  margin-bottom: 10px;
}

.coaches__card-post {
  opacity: 70%;
  margin-bottom: 15px;
}

.coaches__card-link {
  display: inline-block;
  color: var(--dark-red);
  cursor: pointer;
}
</style>