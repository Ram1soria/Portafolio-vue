<script setup>
const educacion = [
  {
    id: 1,
    año: '2025',
    titulo: 'Tecnicatura Universitaria en Programación',
    descripcion:
      'Actualmente estudio Programación en la UTN San Rafael. Me apasiona aprender nuevas tecnologías y aplicarlas en proyectos reales.',
  },
  {
    id: 2,
    año: '2024',
    titulo: 'Curso de Introducción a Python',
    descripcion:
      'En 2024 completé un curso de Python que despertó mi interés por el desarrollo web y la creación de proyectos propios.',
  },
];
</script>

<template>
  <section class="educacion">
    <h2>📘 Educación</h2>
    <div class="educacion-container">
      <div v-for="item in educacion" :key="item.id" class="educacion-card">
        <div class="año">{{ item.año }}</div>
        <h3>{{ item.titulo }}</h3>
        <p>{{ item.descripcion }}</p>
        <a href="#" class="link">Saber más</a>
      </div>
    </div>
  </section>
</template>

<style scoped>
.educacion {
  background: linear-gradient(to bottom right, #0d1b2a, #1b263b);
  border-radius: 12px;
  padding: 2rem;
  margin: 2rem auto;
  max-width: 700px;
  text-align: center;
  color: #e0e6ed;
  box-shadow: 0 0 10px rgba(0, 0, 50, 0.4);
}

.educacion h2 {
  font-size: 2rem;
  font-weight: 700;
  margin-bottom: 2rem;
  color: #c7d5e0;
  letter-spacing: 1px;
}

.educacion-container {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.educacion-card {
  background-color: rgba(23, 42, 58, 0.95);
  border-radius: 16px;
  padding: 1.5rem;
  box-shadow: 0 0 12px rgba(0, 170, 255, 0.15);
  transition: all 0.3s ease;
  text-align: center;
}

.educacion-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 0 18px rgba(0, 170, 255, 0.3);
}

.año {
  display: inline-block;
  background-color: #0096c7;
  color: #fff;
  font-weight: bold;
  padding: 0.4rem 1rem;
  border-radius: 9999px;
  margin-bottom: 1rem;
  font-size: 1rem;
  box-shadow: 0 0 8px rgba(0, 150, 200, 0.6);
}

h3 {
  font-size: 1.3rem;
  color: #dce9f5;
  margin-bottom: 0.5rem;
}

p {
  font-size: 1rem;
  line-height: 1.5;
  color: #b9c6d4;
  margin-bottom: 1rem;
}

.link {
  color: #5cd2ff;
  text-decoration: none;
  font-weight: 600;
  transition: color 0.3s;
}

.link:hover {
  color: #8be9ff;
}
</style>
