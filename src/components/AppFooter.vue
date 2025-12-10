<template>
  <footer class="footer">
    <div class="footer__info-container">
      <div class="footer__logo-container">
        <a href="#!" class="footer__logo">ROBO.SCHOOL</a>
      </div>
      <p class="footer__rights">© ROBO.SCHOOL</p>
    </div>
    <div class="footer__contact-container">
      <a href="tel:+78000001122" class="footer__contact">+7 800 000 11 22</a>
    </div>
  </footer>
</template>

<style scoped>
  .footer {
  display: flex;
  justify-content: space-between;
  background-color: var(--accent-bgc);
  padding: 30px 100px;
}

.footer__logo {
  font-size: 27px;
  font-weight: var(--fw-bold);
  color: var(--accent-c-text);
  margin-bottom: 5px;
}

.footer__rights {
  font-size: 14px;
  color: var(--accent-c-text);
}

.footer__contact {
  font-size: 27px;
  font-weight: var(--fw-accent-text);
  color: var(--accent-c-text);
}
</style>