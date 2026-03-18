<script setup>
import { ref, computed, onMounted, watch } from 'vue'

// --- ESTADO Y MODELO ---
const usuario = ref("Usuario") 
const nuevoLibro = ref({ titulo: '', autor: '', categoria: '' })
const libros = ref([])
const STORAGE_KEY = 'catalogo-nova-vibrante-v2'

// --- PERSISTENCIA ---
onMounted(() => {
  const datos = localStorage.getItem(STORAGE_KEY)
  if (datos) {
    try {
      const parseados = JSON.parse(datos)
      if (Array.isArray(parseados)) libros.value = parseados
    } catch (e) { console.error("Error de sincronización", e) }
  } else {
    // Carga inicial por defecto
    libros.value = [
      { id: 1, titulo: "Transmutar", autor: "Gabriel Benelli", categoria: "Literatura" },
      { id: 2, titulo: "Dominio Vigente", autor: "Gabriel Benelli", categoria: "Cine" }
    ]
  }
})

watch(libros, (nuevaLista) => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(nuevaLista))
}, { deep: true })

// --- MÉTODOS ---
const agregarLibro = () => {
  if (nuevoLibro.value.titulo.trim() && nuevoLibro.value.autor.trim()) {
    libros.value.push({
      id: Date.now(),
      titulo: nuevoLibro.value.titulo,
      autor: nuevoLibro.value.autor,
      categoria: nuevoLibro.value.categoria || 'General'
    })
    nuevoLibro.value = { titulo: '', autor: '', categoria: '' }
  }
}

const eliminarLibro = (id) => {
  if(confirm("¿Eliminar esta obra del registro oficial?")) {
    libros.value = libros.value.filter(l => l.id !== id)
  }
}

// Función para Exportar a Excel (CSV)
const exportarExcel = () => {
  if (libros.value.length === 0) return alert("No hay datos para exportar")
  
  // Cabecera del archivo
  let csvContent = "ID,Titulo,Autor,Categoria\n"
  
  // Contenido de los libros
  libros.value.forEach(libro => {
    csvContent += `${libro.id},"${libro.titulo}","${libro.autor}","${libro.categoria}"\n`
  })

  // Crear el archivo y descargarlo
  const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' })
  const url = URL.createObjectURL(blob)
  const link = document.createElement("a")
  link.setAttribute("href", url)
  link.setAttribute("download", "Catalogo_Editorial_Nova.csv")
  link.style.visibility = 'hidden'
  document.body.appendChild(link)
  link.click()
  document.body.removeChild(link)
}

const totalLibros = computed(() => libros.value.length)
</script>

<template>
  <div class="main-container">
    <header>
      <h1 class="titulo-vibrante">Editorial Nova</h1>
      <p class="welcome-text">Panel de Control | <strong>{{ usuario }}</strong></p>
      <div class="header-actions">
        <span class="badge">Registros: {{ totalLibros }}</span>
        <button @click="exportarExcel" class="btn-export">📊 Exportar Catálogo</button>
      </div>
    </header>

    <section class="formulario">
      <h2 class="form-title">Nueva Obra</h2>
      <form @submit.prevent="agregarLibro">
        <input v-model="nuevoLibro.titulo" placeholder="Título" required>
        <input v-model="nuevoLibro.autor" placeholder="Autor" required>
        
        <select v-model="nuevoLibro.categoria" required>
          <option value="">Categoría...</option>
          <optgroup label="Literatura & Ficción">
            <option value="Novela">Novela</option>
            <option value="Poesía">Poesía</option>
            <option value="Cuento">Cuento</option>
            <option value="Terror">Terror</option>
            <option value="Ciencia Ficción">Ciencia Ficción</option>
            <option value="Fantasía">Fantasía</option>
          </optgroup>
          <optgroup label="Conocimiento & Académico">
            <option value="Técnico">Técnico / IT</option>
            <option value="Ensayo">Ensayo</option>
            <option value="Historia">Historia</option>
            <option value="Social">Ciencias Sociales</option>
            <option value="Científico">Científico</option>
          </optgroup>
          <optgroup label="Artes & Varios">
            <option value="Cine">Cine / Audiovisual</option>
            <option value="Arte">Arte / Diseño</option>
            <option value="Biografía">Biografía</option>
            <option value="Autoayuda">Autoayuda</option>
          </optgroup>
        </select>
        
        <button type="submit" class="btn-add">Añadir</button>
      </form>
    </section>

    <section class="lista-seccion">
      <div v-if="libros.length > 0" class="grid-libros">
        <div v-for="libro in libros" :key="libro.id" class="card">
          <span class="tag">{{ libro.categoria }}</span>
          <h3>{{ libro.titulo }}</h3>
          <p class="autor-name">Por {{ libro.autor }}</p>
          <button @click="eliminarLibro(libro.id)" class="btn-delete">Eliminar</button>
        </div>
      </div>
      <div v-else class="empty-state">Biblioteca vacía</div>
    </section>
  </div>
</template>

<style>
:root {
  --electric-blue: #00d2ff;
  --neon-glow: rgba(0, 210, 255, 0.6);
  --dark-bg: #0f172a;
}

body { margin: 0; background: #f1f5f9; font-family: 'Inter', sans-serif; }

.main-container { max-width: 1000px; margin: 0 auto; padding: 40px 20px; }

header { 
  background: var(--dark-bg); color: white; padding: 3rem 2rem; 
  border-radius: 30px; margin-bottom: 40px; text-align: center;
  box-shadow: 0 20px 50px rgba(0,0,0,0.3); border: 1px solid #1e293b;
}

.titulo-vibrante {
  font-size: 3.5rem; margin: 0;
  background: linear-gradient(90deg, var(--electric-blue), #fff, var(--electric-blue));
  background-size: 200% auto;
  -webkit-background-clip: text; -webkit-text-fill-color: transparent;
  animation: shine 4s linear infinite;
  filter: drop-shadow(0 0 15px var(--neon-glow));
  font-weight: 900; text-transform: uppercase;
}

@keyframes shine { to { background-position: 200% center; } }

.header-actions { display: flex; justify-content: center; align-items: center; gap: 20px; margin-top: 20px; }

.btn-export {
  background: transparent; color: var(--electric-blue); border: 1px solid var(--electric-blue);
  padding: 8px 16px; border-radius: 12px; cursor: pointer; font-weight: bold; transition: 0.3s;
}
.btn-export:hover { background: var(--electric-blue); color: var(--dark-bg); }

.badge { 
  background: rgba(0,210,255,0.1); color: var(--electric-blue); 
  padding: 8px 20px; border-radius: 30px; font-weight: bold; font-size: 0.9rem;
}

.formulario { 
  background: white; padding: 35px; border-radius: 25px; 
  box-shadow: 0 10px 30px rgba(0,0,0,0.05); margin-bottom: 40px;
}

form { display: grid; grid-template-columns: 2fr 1.5fr 1.5fr auto; gap: 15px; }

@media (max-width: 768px) { form { grid-template-columns: 1fr; } }

input, select { 
  padding: 14px; border-radius: 15px; border: 2px solid #f1f5f9; background: #f8fafc;
}

input:focus, select:focus { border-color: var(--electric-blue); outline: none; }

.btn-add { 
  background: var(--electric-blue); color: white; border: none; 
  padding: 0 30px; border-radius: 15px; font-weight: bold; cursor: pointer;
}

.grid-libros { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 25px; }

.card { 
  background: white; border-radius: 24px; padding: 30px; transition: 0.4s;
  border: 1px solid #f1f5f9; display: flex; flex-direction: column;
}

.card:hover { transform: translateY(-10px); border-color: var(--electric-blue); box-shadow: 0 20px 40px rgba(0,0,0,0.1); }

.tag { 
  font-size: 0.7rem; color: var(--electric-blue); background: #e0faff; 
  padding: 5px 12px; border-radius: 10px; font-weight: 800; width: fit-content; margin-bottom: 15px;
}

.card h3 { font-size: 1.5rem; margin: 0 0 10px 0; color: #1e293b; }
.autor-name { color: #64748b; font-size: 0.9rem; margin-bottom: 30px; flex-grow: 1; }

.btn-delete { 
  background: #fff1f0; color: #ff4d4f; border: none; padding: 12px; 
  border-radius: 12px; font-weight: bold; cursor: pointer; transition: 0.2s;
}
.btn-delete:hover { background: #ff4d4f; color: white; }

.empty-state { text-align: center; padding: 60px; color: #cbd5e1; font-weight: bold; }
</style>