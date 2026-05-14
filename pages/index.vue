<!--
  Главная страница приложения (Landing page)

  Здесь пользователь впервые попадает в приложение.
  Есть кнопки навигации на другие страницы.
-->

<template>
  <div class="hero">
    <!-- ===== HERO КАРТОЧКА ===== -->
    <div class="card">
      <h1>🚀 Nuxt.js Mini App</h1>

      <!-- Описание проекта -->
      <p>SSR приложение с красивым UI и маршрутизацией</p>

      <!-- Кнопки перехода -->
      <div class="buttons">
        <NuxtLink class="btn" to="/home">Open Dashboard</NuxtLink>
        <NuxtLink class="btn secondary" to="/about">About</NuxtLink>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* Центрирование блока */
.hero {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 70vh;
}

/* Glassmorphism карточка */
.card {
  background: rgba(255, 255, 255, 0.08);
  padding: 40px;
  border-radius: 16px;
  text-align: center;
  backdrop-filter: blur(12px);
  box-shadow: 0 10px 30px rgba(0,0,0,0.3);
}

/* Заголовок */
.card h1 {
  margin-bottom: 10px;
}

/* Описание */
.card p {
  opacity: 0.8;
}

/* Кнопки */
.buttons {
  margin-top: 20px;
  display: flex;
  gap: 10px;
  justify-content: center;
}

/* Основная кнопка */
.btn {
  padding: 10px 18px;
  background: #38bdf8;
  color: black;
  border-radius: 8px;
  text-decoration: none;
  font-weight: bold;
}

/* Вторичная кнопка */
.btn.secondary {
  background: transparent;
  border: 1px solid white;
  color: white;
}
</style>