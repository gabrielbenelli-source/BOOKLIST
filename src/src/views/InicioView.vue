<template>
  <div class="inicio">
    <h1>Editorial Nova</h1>
    <p>Bienvenido al sistema de gestión, <strong>Gabriel Alejandro</strong>.</p>
    <div class="stats-card">
      <p>Utiliza el menú superior para navegar por el catálogo o registrar nuevas obras.</p>
      <router-link to="/libros" class="btn">Ir al Catálogo</router-link>
    </div>
  </div>
</template>

<style scoped>
.inicio { text-align: center; padding: 40px; }
.stats-card { background: #f0f4f8; padding: 20px; border-radius: 12px; display: inline-block; }
.btn { background: #42b883; color: white; padding: 10px 20px; border-radius: 5px; text-decoration: none; display: inline-block; margin-top: 15px; }
</style>