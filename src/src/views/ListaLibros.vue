<script setup>
import { ref, onMounted, watch } from 'vue'

const nuevoLibro = ref({ titulo: '', autor: '', categoria: '' })

// 1. Intentamos cargar los libros guardados o empezamos con una lista vacía
const libros = ref(JSON.parse(localStorage.getItem('mis-libros')) || [
  { id: 1, titulo: "Transmutar", autor: "Gabriel Benelli", categoria: "Literatura" }
])

// 2. "Vigilamos" la lista de libros: si cambia, la guardamos automáticamente
watch(libros, (nuevaLista) => {
  localStorage.setItem('mis-libros', JSON.stringify(nuevaLista))
}, { deep: true }) // 'deep' es para que detecte cambios dentro de los objetos del array

const agregarLibro = () => {
  if (nuevoLibro.value.titulo && nuevoLibro.value.autor) {
    libros.value.push({ id: Date.now(), ...nuevoLibro.value })
    nuevoLibro.value = { titulo: '', autor: '', categoria: '' }
  }
}

const eliminarLibro = (id) => {
  libros.value = libros.value.filter(l => l.id !== id)
}
</script>