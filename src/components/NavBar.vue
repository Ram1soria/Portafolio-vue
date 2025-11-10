<template>
  <nav class="navbar">
    <div class="navbar-container">
      <h1 class="navbar-logo">Mi Portafolio</h1>
      <ul class="navbar-menu">
        <li v-for="nav in navegacion" :key="nav.id">
          <a :href="nav.enlace" class="nav-item">{{ nav.nombre }}</a>
        </li>
      </ul>
    </div>
  </nav>
</template>

<script setup>
import { ref } from 'vue';

const navegacion = ref([
  { id: 1, nombre: 'Educación', enlace: '#educacion' },
  { id: 2, nombre: 'Experiencia', enlace: '#experiencia' },
  { id: 3, nombre: 'Proyectos', enlace: '#proyectos' },
  { id: 4, nombre: 'Habilidades', enlace: '#habilidades' },
  { id: 5, nombre: 'Intereses', enlace: '#intereses' }
]);
</script>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap");

.navbar {
  background: linear-gradient(135deg, #1a2a40, #243b55);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
  padding: 1rem 2rem;
  position: sticky;
  top: 0;
  z-index: 1000;
  font-family: "Poppins", sans-serif;
}

.navbar-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.navbar-logo {
  color: #e3f2fd;
  font-size: 1.4rem;
  font-weight: 600;
  letter-spacing: 1px;
}

.navbar-menu {
  display: flex;
  list-style: none;
  gap: 1.5rem;
}

.nav-item {
  color: #d1e8ff;
  text-decoration: none;
  font-weight: 500;
  position: relative;
  transition: color 0.3s ease;
  padding: 0.4rem 0.8rem;
  border-radius: 8px;
}

.nav-item::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: 0;
  width: 0%;
  height: 2px;
  background-color: #5daeff;
  transition: width 0.3s ease;
}

.nav-item:hover {
  color: #ffffff;
  background-color: rgba(93, 174, 255, 0.1);
}

.nav-item:hover::after {
  width: 100%;
}

/* Responsive */
@media (max-width: 768px) {
  .navbar-container {
    flex-direction: column;
    gap: 1rem;
  }

  .navbar-menu {
    flex-direction: column;
    align-items: center;
    gap: 0.8rem;
  }

  .nav-item {
    font-size: 1rem;
  }
}
</style>
