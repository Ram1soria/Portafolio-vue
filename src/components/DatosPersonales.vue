<script setup>
import linkedin from '/src/assets/linkedin_icon.svg';
import instagram from '/src/assets/instagram_icon.svg';
import github from '/src/assets/github_icon.svg';
import cv from '/src/assets/cv_resume_icon.svg';

const title = 'Ramiro Soria';
const descripcion = 'Estudiante de Programación - UTN';
const residencia = 'Lujan De Cuyo, Mendoza, Argentina';
const presentacion = '¡Hola! Soy Ramiro, estudiante de programación con muchas ganas de seguir aprendiendo y creciendo en el desarrollo web. Me apasiona crear proyectos que combinen diseño y funcionalidad mientras aprendo nuevas tecnologías.';
const redesSociales = [
  { id: 1, name: 'Instagram', src: instagram, url: 'https://www.instagram.com/ramis.soriaok/' },
  { id: 2, name: 'github', src: github, url: '' },
  { id: 3, name: 'curriculum', src: cv, url: '' },
];
const telefono = '+54 9 2613 34-1420';
</script>

<template>
  <section class="perfil">
    <div class="card">
      <h1>{{ title }}</h1>
      <h2>{{ descripcion }}</h2>
      <p>{{ presentacion }}</p>

      <ul class="redes">
        <li v-for="red in redesSociales" :key="red.id">
          <a :href="red.url" target="_blank" rel="noopener">
            <img class="icono" :src="red.src" width="35rem" :alt="red.name" />
          </a>
        </li>
      </ul>

      <div class="info">
        <h3>📞 {{ telefono }}</h3>
        <h4>📍 {{ residencia }}</h4>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* Paleta fría moderna */
:root {
  --color-fondo: #0f172a;
  --color-card: #1e293b;
  --color-acento: #38bdf8;
  --color-texto: #e2e8f0;
  --color-secundario: #94a3b8;
}

.perfil {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 2rem;
  background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
  min-height: 100vh;
}

.card {
  background-color: var(--color-card);
  border-radius: 1.5rem;
  padding: 2rem;
  width: 100%;
  max-width: 600px;
  text-align: center;
  box-shadow: 0 8px 20px rgba(56, 189, 248, 0.2);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(56, 189, 248, 0.3);
}

h1 {
  font-size: 2.5rem;
  color: var(--color-acento);
  margin-bottom: 0.5rem;
}

h2 {
  color: var(--color-secundario);
  font-size: 1.2rem;
  margin-bottom: 1rem;
}

p {
  font-size: 1.1rem;
  color: var(--color-texto);
  margin-bottom: 1.5rem;
  line-height: 1.6;
}

.redes {
  display: flex;
  justify-content: center;
  gap: 1rem;
  list-style: none;
  margin-bottom: 1.5rem;
  padding: 0;
}

.icono {
  background-color: var(--color-texto);
  border-radius: 50%;
  padding: 0.4rem;
  box-shadow: 0 0 10px rgba(56, 189, 248, 0.3);
  transition: all 0.3s ease;
}

.icono:hover {
  background-color: var(--color-acento);
  transform: scale(1.1);
  box-shadow: 0 0 15px rgba(56, 189, 248, 0.6);
}

.info h3, .info h4 {
  color: var(--color-secundario);
  font-weight: 500;
  margin: 0.5rem 0;
}
</style>
