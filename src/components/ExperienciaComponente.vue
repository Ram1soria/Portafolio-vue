<script setup>
import icono1 from '/src/assets/ventas.svg';
import icono2 from '/src/assets/ecomerce.svg';
import icono3 from '/src/assets/configuracion.svg';
import icono4 from '/src/assets/uiux.svg';
import icono5 from '/src/assets/watch.svg';

import { ref } from 'vue';

const titulo = 'Experiencia y Prácticas';
const fecha = '2024 - Actualidad';
const experiencias = ref([
  {
    id: 1,
    src: icono1,
    parrafo:
      'Desarrollé pequeños proyectos personales con HTML, CSS y JavaScript para practicar mis habilidades y mejorar en el diseño de interfaces web.',
  },
  {
    id: 2,
    src: icono2,
    parrafo:
      'Realicé ejercicios y miniaplicaciones en Python, aplicando lo aprendido en el curso de introducción y reforzando mi lógica de programación.',
  },
  {
    id: 3,
    src: icono3,
    parrafo:
      'Aprendí los fundamentos del control de versiones con Git y GitHub, subiendo mis primeros repositorios y colaborando en proyectos de estudio.',
  },
  {
    id: 4,
    src: icono4,
    parrafo:
      'Experimenté con conceptos básicos de desarrollo web, combinando HTML, CSS y algo de Vue.js para crear sitios simples pero funcionales.',
  },
  {
    id: 5,
    src: icono5,
    parrafo:
      'Participo activamente en prácticas y desafíos de programación, buscando mejorar mis conocimientos y aprender de la comunidad.',
  },
]);
</script>

<template>
  <div class="experience-section">
    <h2 class="titulo">
      💻 {{ titulo }}
    </h2>
    <p class="fecha">{{ fecha }}</p>

    <div class="cards-container">
      <div v-for="experiencia in experiencias" :key="experiencia.id" class="card">
        <div class="icono">
          <img :src="experiencia.src" alt="Icono" />
        </div>
        <p class="texto">{{ experiencia.parrafo }}</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap");

.experience-section {
  color: #e0e8f0;
  background: linear-gradient(180deg, #0d1b2a, #1b263b);
  padding: 3rem 2rem;
  border-radius: 1rem;
  box-shadow: 0 0 30px rgba(0, 100, 200, 0.2);
  font-family: "Poppins", sans-serif;
  text-align: center;
  width: min(900px, 90%);
  margin: 2rem auto;
}

.titulo {
  font-size: 1.8rem;
  font-weight: 600;
  color: #9cc9ff;
  margin-bottom: 0.5rem;
}

.fecha {
  color: #7da0c8;
  font-size: 1rem;
  margin-bottom: 2rem;
}

.cards-container {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.card {
  background: rgba(17, 37, 59, 0.8);
  border: 1px solid rgba(85, 140, 180, 0.3);
  border-radius: 1rem;
  padding: 1.5rem;
  display: flex;
  align-items: center;
  gap: 1rem;
  box-shadow: 0 0 15px rgba(0, 100, 255, 0.15);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 0 25px rgba(0, 150, 255, 0.3);
}

.icono img {
  width: 45px;
  height: 45px;
  filter: drop-shadow(0 0 5px rgba(0, 180, 255, 0.5));
}

.texto {
  color: #cfd9e8;
  font-size: 0.95rem;
  text-align: left;
  line-height: 1.6;
}
</style>
