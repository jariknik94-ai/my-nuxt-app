<!--
  Главный layout Nuxt приложения

  Функции:
  - Navbar (меню навигации)
  - Активная подсветка текущей страницы
  - Анимации hover и active состояния
  - Плавные переходы страниц
  - Адаптив под мобильные устройства
-->

<template>
  <div class="app">

    <!--  NAVBAR  -->
    <header class="navbar">
      <!-- Логотип -->
      <div class="logo">Nuxt App</div>

      <!-- Навигационное меню -->
      <nav class="nav-links">

        <!--
          NuxtLink автоматически добавляет классы:
          - router-link-active
          - router-link-exact-active (точное совпадение маршрута)
        -->

        <NuxtLink to="/">Home</NuxtLink>
        <NuxtLink to="/home">Dashboard</NuxtLink>
        <NuxtLink to="/about">About</NuxtLink>

      </nav>
    </header>

    <!--  КОНТЕНТ СТРАНИЦ  -->
    <main class="content">
      <!-- Здесь Nuxt подставляет страницы из /pages -->
      <NuxtPage />
    </main>

  </div>
</template>

<style scoped>

/*  ОБЩИЙ СТИЛЬ  */
.app {
  font-family: Arial, sans-serif;
  min-height: 100vh;
  background: linear-gradient(135deg, #0f172a, #1e293b);
  color: white;
}

/*  NAVBAR  */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;

  padding: 16px 30px;
  background: rgba(255, 255, 255, 0.06);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

/* Логотип */
.logo {
  font-weight: bold;
  font-size: 18px;
}

/*  ССЫЛКИ  */
.nav-links {
  display: flex;
  gap: 20px;
}

/* Базовый стиль ссылок */
.nav-links a {
  color: white;
  text-decoration: none;
  padding: 6px 10px;
  border-radius: 8px;
  transition: all 0.3s ease;
}

/* Hover эффект */
.nav-links a:hover {
  background: rgba(56, 189, 248, 0.2);
  color: #38bdf8;
}

/*  АКТИВНАЯ СТРАНИЦА  */
/* Точное совпадение маршрута (основной фикс) */
.nav-links a.router-link-exact-active {
  background: #38bdf8;
  color: black;
  font-weight: bold;
  box-shadow: 0 0 12px rgba(56, 189, 248, 0.6);
}

/* fallback (на случай вложенных маршрутов) */
.nav-links a.router-link-active {
  border-bottom: 2px solid #38bdf8;
}

/*  КОНТЕНТ  */
.content {
  padding: 30px;
}

/*  АНИМАЦИЯ ПЕРЕХОДОВ СТРАНИЦ  */
.page-enter-active,
.page-leave-active {
  transition: all 0.3s ease;
}

.page-enter-from {
  opacity: 0;
  transform: translateY(10px);
}

.page-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

/*  АДАПТИВ  */
@media (max-width: 768px) {

  .navbar {
    flex-direction: column;
    gap: 10px;
    text-align: center;
  }

  .nav-links {
    flex-direction: column;
    gap: 10px;
  }

  .content {
    padding: 15px;
  }
}

</style>