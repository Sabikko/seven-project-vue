<template>
  <header class="header">
    <div class="header__logo-container">
      <a href="#!" class="header__logo">ROBO.SCHOOL</a>
    </div>
    <nav class="header__menu-container">
      <ul class="header__menu">
        <li class="menu__item">
          <a href="#about" class="menu__item-link">О школе</a>
        </li>
        <li class="menu__item">
          <a href="#coaches" class="menu__item-link">Тренеры</a>
        </li>
        <li class="menu__item">
          <a href="#price" class="menu__item-link">Стоимость</a>
        </li>
      </ul>
    </nav>
    <div class="header__contact-container">
      <a href="tel:+78000001122" class="header__contact">+7 800 000 11 22</a>
    </div>
  </header>
</template>

<style scoped>
  .header {
  position: absolute;
  width: 100%;
  padding: 30px 100px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  z-index: 4;
}

.header__logo {
  font-size: 27px;
  font-weight: var(--fw-bold);
  color: var(--accent-c-text);
}

.header__menu {
  list-style: none;
  display: flex;
  gap: 40px;
}

.menu__item-link {
  color: var(--accent-c-text);
}

.header__contact {
  font-size: 27px;
  font-weight: var(--fw-accent-text);
  color: var(--accent-c-text);
}
</style>