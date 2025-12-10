<script setup>
  const props = defineProps({
    title: String,
    price: String,
    desc: String
  })
</script>

<template>
  <li class="price__list-item">
    <arcticle class="price__item-card">
      <h3 class="price__card-title title-three">{{title}}</h3>
      <div class="price__card-info-container">
        <span class="price__card-price">{{price}}</span>
        <p class="price__card-desc">{{desc}}</p>
      </div>
      <a href="#feedback" class="price__card-link">Оставить заявку</a>
    </arcticle>
  </li>
</template>

<style scoped>
.price__item-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between;
  padding: 40px;
  border: 1px solid var(--black-op20);
  border-radius: 20px;
  height: 460px;
  transition: all .3s;
}

.price__item-card:hover {
  background-color: var(--accent-bgc);
  color: var(--accent-c-text);
  transform: scale(1.05);
}

.title-three {
  font-size: 30px;
  font-weight: var(--fw-accent-text);
}

.price__card-title {
  margin-bottom: 45px;
}

.price__card-info-container {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.price__card-price {
  font-size: 50px;
  font-weight: var(--fw-accent-text);
  margin-bottom: 15px;
}

.price__card-desc {
  text-align: center;
  text-wrap: balance;
  margin-bottom: 50px;
}

.price__card-link {
  width: 100%;
  padding: 25px 0;
  text-align: center;
  background-color: var(--dark-red);
  color: var(--accent-c-text);
  border-radius: 5px;
}
</style>
