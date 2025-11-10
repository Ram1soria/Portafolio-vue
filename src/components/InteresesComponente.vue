<script setup>
import { ref } from 'vue';

const intereses = ref([
  {
    id: 1,
    titulo: 'Aprender nuevas tecnologías',
    descripcion:
      'Me gusta investigar sobre HTML, CSS y JavaScript, e ir entendiendo cómo funcionan juntos.',
  },
  {
    id: 2,
    titulo: 'Desarrollo de pequeños proyectos',
    descripcion:
      'Disfruto creando páginas web simples y practicando con ejemplos que me ayudan a mejorar.',
  },
  {
    id: 3,
    titulo: 'Trabajo en equipo',
    descripcion:
      'Me interesa participar en proyectos grupales para aprender de otros compañeros y compartir ideas.',
  },
  {
    id: 4,
    titulo: 'Videojuegos y tecnología',
    descripcion:
      'Me inspiran los videojuegos y me interesa conocer cómo se programan y diseñan.',
  },
  {
    id: 5,
    titulo: 'Diseño y creatividad',
    descripcion:
      'Me gusta pensar en cómo hacer que una interfaz se vea clara y atractiva para el usuario.',
  },
]);
</script>

<template>
  <div class="card">
    <h3 class="titulo">INTERESES</h3>
    <ul class="listado">
      <li v-for="interes in intereses" :key="interes.id" class="item">
        <span class="icono">•</span>
        <p>
          <strong>{{ interes.titulo }}:</strong> {{ interes.descripcion }}
        </p>
      </li>
    </ul>
  </div>
</template>

<style scoped>
.card {
  display: flex;
  flex-direction: column;
  padding: 2rem;
  background-color: rgb(28, 41, 52);
  border-radius: 15px;
  box-shadow: 0px 4px 10px rgba(0, 0, 0, 0.3);
  color: var(--vt-c-white-soft);
}

.titulo {
  font-size: 1.5rem;
  color: coral;
  margin-bottom: 1rem;
  text-align: left;
}

.listado {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.item {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  padding: 1rem;
  background-color: rgba(255, 255, 255, 0.05);
  border-left: 4px solid coral;
  border-radius: 10px;
  transition: background-color 0.3s ease;
}

.item:hover {
  background-color: rgba(255, 127, 80, 0.1);
}

.icono {
  color: burlywood;
  font-size: 1.5rem;
  line-height: 1;
}

p {
  margin: 0;
  color: var(--vt-c-white-soft);
  font-size: 1rem;
}
</style>
