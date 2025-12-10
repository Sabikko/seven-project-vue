<script setup>
import { ref } from 'vue'

const emit = defineEmits(['closeProfile'])

const props = defineProps({
  coach: Object
})

const closeProfileCoach = () => {
  emit('closeProfile', false);
}

const nameSection = ref('education')

const openSection = (aboutTitle) => {
  if (nameSection.value !== aboutTitle) {
    nameSection.value = aboutTitle;
  }
}

const viewSection = () => {
  const section = nameSection.value;
  return props.coach.about[section];
}
</script>

<template>
  <div class="drawer"></div>
  <div class="profile-coach__container">
    <article class="profile-coach">
      <button @click="closeProfileCoach" class="profile-coach__btn-close">Закрыть</button>
      <div class="profile-coach__top-content">
        <div class="profile-coach__img-container">
          <img class="profile-coach-img" :src="coach.image" />
        </div>
        <div class="profile-coach__info-container">
          <p class="profile-coach__fullname">{{ coach.fullname }}</p>
          <p class="profile-coach__post">{{ coach.post }}</p>
          <div class="profile-coach__sm-container">
            <a href="#!" class="profile-coach__sm-link">
              <svg class="profile-coach__sm-icon" viewBox="0 0 30 30">
                <use href="../../facebook.svg"></use>
              </svg>
            </a>
            <a href="#!" class="profile-coach__sm-link">
              <svg class="profile-coach__sm-icon" viewBox="0 0 30 30">
                <use href="../../instagram.svg"></use>
              </svg>
            </a>
          </div>
        </div>
      </div>
      <div class="profile-coach__bottom-content">
        <ul class="profile-coach__nav">
          <li class="profile-coach__nav-item">
            <button
              @click="openSection('education')"
              :disabled="nameSection === 'education'"
              :class="{
                'profile-coach__nav-item-btn': true,
                'profile-coach__item-btn-active': nameSection === 'education',
              }"
            >
              Образование
            </button>
          </li>
          <li class="profile-coach__nav-item">
            <button
              @click="openSection('experience')"
              :disabled="nameSection === 'experience'"
              :class="{
                'profile-coach__nav-item-btn': true,
                'profile-coach__item-btn-active': nameSection === 'experience',
              }"
            >
              Опыт работы
            </button>
          </li>
          <li class="profile-coach__nav-item">
            <button
              @click="openSection('awards')"
              :disabled="nameSection === 'awards'"
              :class="{
                'profile-coach__nav-item-btn': true,
                'profile-coach__item-btn-active': nameSection === 'awards',
              }"
            >
              Награды
            </button>
          </li>
        </ul>
        <div class="profile-coach__desc-container">
          <p class="profile-coach__desc">
            {{ viewSection() }}
          </p>
        </div>
      </div>
    </article>
  </div>
</template>

<style scoped>

.drawer {
  position: fixed;
  left: 0;
  top: 0;
  z-index: 2;
  width: 100vw;
  height: 100vh;
  background-color: var(--accent-bgc);
  opacity: 11%;
}

.profile-coach__container {
  position: fixed;
  top: 50%;
  left: 50%;
  z-index: 3;
  transform: translate(-50%, -50%);
}

.profile-coach {
  position: relative;
  width: 55vw;
  background-color: var(--white);
  padding: 35px;
  border-radius: 20px;
  height: 85vh;
}

.profile-coach__btn-close {
  position: absolute;
  right: 35px;
  top: 35px;
  border: none;
  background-color: transparent;
  cursor: pointer;
  opacity: 70%;
}

.profile-coach__top-content {
  display: flex;
  margin-bottom: 40px;
}

.profile-coach__img-container {
  max-width: 160px;
  margin-right: 40px;
}

.profile-coach-img {
  border-radius: 20px;
}

.profile-coach__fullname {
  font-size: 24px;
  font-weight: var(--fw-accent-text);
  margin-bottom: 5px;
}

.profile-coach__post {
  opacity: 70%;
  margin-bottom: 10px;
}

.profile-coach__sm-container {
  display: flex;
  gap: 10px;
}

.profile-coach__sm-icon {
  width: 30px;
  height: 30px;
}

.profile-coach__nav {
  list-style: none;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  border-bottom: 1px solid var(--black-op11);
  padding-bottom: 20px;
}

.profile-coach__nav-item-btn {
  font-size: 20px;
  background-color: transparent;
  border: none;
  cursor: pointer;
  opacity: 20%;
  transition: opacity 0.4s;
}

.profile-coach__item-btn-active {
  color: var(--dark-red);
  opacity: 1;
}

.profile-coach__nav-item-btn:hover {
  opacity: 1;
}

.profile-coach__desc-container {
  margin-top: 20px;
}
</style>
