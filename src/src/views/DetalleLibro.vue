<template>
  <div class="detalle">
    <h2>Detalle del Libro</h2>
    <div class="card-detalle">
      <p><strong>ID del Libro:</strong> {{ id }}</p>
      <p>Aquí se mostraría la sinopsis y datos extendidos de la obra seleccionada.</p>
      <router-link to="/libros">← Volver al listado</router-link>
    </div>
  </div>
</template>

<script setup>
defineProps(['id']) // Captura el ID desde la URL dinámicamente
</script>

<style scoped>
.detalle { text-align: center; padding: 20px; }
.card-detalle { border: 2px solid #42b883; display: inline-block; padding: 30px; border-radius: 15px; }
</style>