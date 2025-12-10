<script setup>
  import AppHeader from './components/AppHeader.vue';
  import AppFooter from './components/AppFooter.vue';
  import CardCoachList from './components/CardCoachList.vue';
  import axios from 'axios';
  import { onMounted, ref } from 'vue';
  import ProfileCoach from './components/ProfileCoach.vue';
import CardPriceList from './components/CardPriceList.vue';
  
const items = ref([]);

const profileCoachView = ref(false);

const selectedCoach = ref(null);

const openProfileCoach = (dataCoach) => {
  selectedCoach.value = dataCoach;
  profileCoachView.value = true;
}

const closeProfileCoach = (value) => {
  profileCoachView.value = value;
  selectedCoach.value = null;
}

const rightScroll = () => {
  const listCards = document.querySelector('.coaches__list');
  const gap = parseFloat(window.getComputedStyle(listCards).gap);
  const scrollabElement = document.querySelector('.coaches__scrollab');
  scrollabElement.style.transform = 'translateX(100%)';
  const widthCard = document.querySelector('.coaches__list-item').clientWidth + gap;
  listCards.scrollLeft += widthCard;
}

const leftScroll = () => {
  const listCards = document.querySelector('.coaches__list');
  const gap = parseFloat(window.getComputedStyle(listCards).gap);
  const scrollabElement = document.querySelector('.coaches__scrollab');
  scrollabElement.style.transform = 'translateX(0)';
  const widthCard = document.querySelector('.coaches__list-item').clientWidth + gap;
  listCards.scrollLeft -= widthCard;
}

onMounted(async () => {
  try {
    const response = await axios.get('https://d76488715ff8402d.mokky.dev/coaches');

    items.value = response.data;
    console.log(response.data)
  } catch (error) {
    console.log(error);
  }

})

</script>

<template>
  <ProfileCoach v-if="profileCoachView"
  :coach="selectedCoach"
  @close-profile="closeProfileCoach"/>
  <AppHeader/>
  <main class="content">
    <section class="content__iframe">
      <div class="iframe__info-container">
        <h1 class="iframe__title">ROBO SCHOOL</h1>
        <p class="iframe__desc">
          Курсы повышения квалификации по робототехнике для педагогов начальной школы
        </p>
        <a href="#feedback" class="iframe__link">Записаться на курс</a>
      </div>
      <div class="iframe__img-container">
        <img class="iframe__img" src="/img/hero.png" />
      </div>
    </section>
    <section class="content__about" id="about">
      <p class="about__desc">
        <span class="accent-text">Robo School</span> – учреждение для формирования кадрового
        педагогического резерва в сфере робототехники и программирования
      </p>
      <ul class="about__results">
        <li class="about__result">
          <span class="result__number">10</span>
          <p class="result__desc">УМК по различным направлениям по робототехнике</p>
        </li>
        <li class="about__result">
          <span class="result__number">20</span>
          <p class="result__desc">Школ, в которых запущена робототехника</p>
        </li>
        <li class="about__result">
          <span class="result__number">100</span>
          <p class="result__desc">Педагогов прошедших курсы повышения квалификации</p>
        </li>
        <li class="about__result">
          <span class="result__number">10 000</span>
          <p class="result__desc">Обученных детей на базе собственных центров</p>
        </li>
      </ul>
    </section>
    <section class="content__advantages">
      <h2 class="advantages__title title-two">Что вы получите после курса</h2>
      <ul class="advantages__list">
        <li class="advantages__list-item">
          <h4 class="advantages__item-title title-four">Удостоверение</h4>
          <p class="advantages__item-desc">
            Дающее право преподавать робототехнику для детей 6-12 лет в образовательных учреждениях
          </p>
        </li>
        <li class="advantages__list-item">
          <h4 class="advantages__item-title title-four">Знания</h4>
          <p class="advantages__item-desc">
            По основам разработки учебно-методических комплексов по робототехнике и программированию
          </p>
        </li>
        <li class="advantages__list-item">
          <h4 class="advantages__item-title title-four">
            Практику<span class="tooltip"
              ><button class="tooltip__btn">
                <svg class="tooltip__btn-icon" viewBox="0 0 24 24">
                  <use href="../tooltip-icon.svg"></use>
                </svg>
              </button><span class="tooltip__text">При наличии свободных мест</span
            ></span>
          </h4>
          <p class="advantages__item-desc">
            Возможность пройти практику по преподаванию робототехники на базе R:ED LAB (в оффлайн
            или онлайн формате)
          </p>
        </li>
      </ul>
    </section>
    <section class="content__coaches" id="coaches">
      <h2 class="coaches__title title-two">Профессиональные тренеры</h2>
      <CardCoachList :items="items" @open-profile="openProfileCoach"/>
      <div class="coaches__nav">
        <div class="coaches__scrollab-container">
          <div class="coaches__scrollab"></div>
        </div>
        <div class="coaches__nav-btn-actions">
          <button @click="leftScroll" class="coaches__nav-btn">
            <svg class="coaches__nav-btn-icon" viewBox="0 0 34 34">
              <use href=".././btn-down.svg"></use>
            </svg>
          </button>
          <button @click="rightScroll" class="coaches__nav-btn">
            <svg class="coaches__nav-btn-icon" viewBox="0 0 34 34">
              <use href=".././btn-up.svg"></use>
            </svg>
          </button>
        </div>
      </div>
    </section>
    <section class="content__price" id="price"> 
      <h2 class="price__title title-two">Выберите нужный пакет</h2>
      <CardPriceList/>
    </section>
    <section class="content__feedback" id="feedback">
      <div class="feedback__info-container">
        <p class="feedback__desc">Запишитесь на курс со скидкой 10%</p>
        <p class="feedback__info">Акция действительна до 10 марта 2022 года</p>
      </div>
      <form class="feedback__form">
        <label for="name">
          <input class="form__input" type="text" id="name" placeholder="Имя" required/>
        </label>
        <label for="tel">
          <input class="form__input" type="tel" id="tel" placeholder="Телефон" required/>
        </label>
        <label for="email">
          <input class="form__input" type="email" id="email" placeholder="E-mail" required/>
        </label>
        <button class="form__btn">Оформить заявку</button>
      </form>
    </section>
  </main>
  <AppFooter/>
</template>

<style scoped>
@import './assets/styles/style.css';

.page-fixed {
  position: fixed;
}

.content__iframe {
  display: flex;
  min-height: 100vh;
  background-color: var(--accent-bgc);
}

.iframe__info-container {
  padding-top: 270px;
  padding-left: 280px;
}

.iframe__title {
  color: var(--accent-c-text);
  font-size: 60px;
  font-weight: var(--fw-accent-text);
  margin-bottom: 10px;
  text-transform: uppercase;
}

.iframe__desc {
  color: var(--accent-c-text);
  margin-bottom: 35px;
  max-width: 450px;
}

.iframe__link {
  display: inline-block;
  font-size: 16px;
  color: var(--accent-c-text);
  background-color: var(--dark-red);
  padding: 17px 27px;
  border-radius: 5px;
}

.iframe__img-container {
  position: relative;
  width: 530px;
  height: 80vh;
  margin-left: 50px;
}

.iframe__img {
  position: absolute;
  top: 20vh;
}

.content__about {
  padding: 100px 200px;
}

.about__desc {
  max-width: 70%;
  font-size: 27px;
  margin-bottom: 60px;
}

.about__desc .accent-text {
  font-weight: var(--fw-accent-text);
}

.about__results {
  display: grid;
  gap: 35px;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  list-style: none;
}

.result__number {
  font-size: 55px;
  font-weight: var(--fw-accent-text);
  color: var(--dark-red);
}

.result__desc {
  text-wrap: balance;
  opacity: 70%;
}

.content__advantages {
  background-color: var(--light-gray);
  padding: 80px 200px;
}

.title-two {
  font-size: 42px;
  font-weight: var(--fw-accent-text);
}

.title-four {
  font-size: 24px;
  font-weight: var(--fw-accent-text);
}

.advantages__title {
  margin-bottom: 60px;
}

.advantages__list {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 40px;
  list-style: none;
}

.advantages__item-title {
  margin-bottom: 20px;
}

.advantages__item-title .tooltip {
  position: relative;
  display: inline-flex;
  margin-left: 10px;
}

.advantages__item-title .tooltip .tooltip__btn {
  border: none;
  border-radius: 50%;
  cursor: pointer;
}

.advantages__list-item:nth-of-type(3) .tooltip .tooltip__text {
  position: absolute;
  opacity: 0;
  bottom: 42px;
  width: max-content;
  background-color: var(--bgc-tooltip);
  border-radius: 5px;
  left: 0;
  font-weight: var(--fw-text);
  padding: 15px 18px;
  font-size: 16px;
  box-shadow: 0 2px 8px var(--bx-tooltip);
  transition: opacity .3s;
}

.advantages__item-title .tooltip:hover .tooltip__text {
  opacity: 1;
}

.tooltip__btn-icon {
  width: 24px;
  height: 24px;
}

.advantages__item-desc {
  opacity: 70%;
  text-wrap: balance;
}

.content__coaches {
  padding: 100px 200px;
}

.coaches__title {
  margin-bottom: 60px;
}

.coaches__nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.coaches__scrollab-container {
  height: 5px;
  width: 25%;
  background-color: var(--black-op08);
  border-radius: 10px;
}

.coaches__scrollab {
  height: 100%;
  background-color: var(--accent-bgc);
  border-radius: 10px;
  width: 50%;
  transition: transform .3s;
  transform: translateX(0);
}

.coaches__nav-btn-actions {
  display: flex;
  gap: 10px;
}

.coaches__nav-btn {
  border: none;
  border-radius: 50%;
  background-color: transparent;
  cursor: pointer;
}

.coaches__nav-btn-icon {
  width: 34px;
  height: 34px;
}

.content__price {
  padding: 100px 200px;
}

.price__title {
  margin-bottom: 80px;
}

.content__feedback {
  position: relative;
  padding: 80px 200px;
  background-color: var(--dark-red);
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 60px;
  color: var(--accent-c-text);
}

.content__feedback::after {
  position: absolute;
  content: '';
  width: 100%;
  background-image: url('/img/percents.png');
  background-repeat: repeat-x;
  height: 100px;
  bottom: 0;
  left: 0;
}

.feedback__desc {
  font-weight: var(--fw-accent-text);
  font-size: 36px;
  margin-bottom: 20px;
  line-height: 1.3;
}

.feedback__form {
  display: flex;
  flex-direction: column;
  gap: 10px;
  z-index: 2;
}

.form__input {
  width: 80%;
  font-size: 18px;
  padding: 18px 20px;
  background-color: var(--bgc-input);
  border: none;
  outline: none;
  border-radius: 5px;
  font-family: inherit;
}

.form__input::placeholder {
  color: var(--c-placeholder-text);
}

.form__btn {
  width: 80%;
  background-color: var(--accent-bgc);
  color: var(--accent-c-text);
  padding: 19px 0;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

</style>
