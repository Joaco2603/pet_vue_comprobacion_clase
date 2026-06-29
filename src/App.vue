<template>
  <div class="app">
    <header class="hero">
      <div class="hero__icon">🐾</div>
      <h1 class="hero__title">Pet Manager</h1>
      <p class="hero__subtitle">Administrá tus mascotas de forma simple y rápida</p>
    </header>

    <div class="layout">
      <aside class="form-section">
        <h2 class="form-section__title">➕ Nueva mascota</h2>
        <form class="pet-form" @submit.prevent="addPet">
          <div class="form-group">
            <label for="name">Nombre</label>
            <input id="name" v-model="form.name" type="text" placeholder="Ej: Firulais" />
          </div>

          <div class="form-group">
            <label for="species">Especie</label>
            <select id="species" v-model="form.species">
              <option value="" disabled>Seleccioná una especie</option>
              <option>Perro</option>
              <option>Gato</option>
              <option>Ave</option>
              <option>Conejo</option>
              <option>Otro</option>
            </select>
          </div>

          <div class="form-group">
            <label for="age">Edad</label>
            <input id="age" v-model.number="form.age" type="number" min="0" placeholder="Ej: 3" />
          </div>

          <div class="form-group">
            <label for="owner">Propietario</label>
            <input id="owner" v-model="form.owner" type="text" placeholder="Ej: Juan Pérez" />
          </div>

          <div class="form-group checkbox-group">
            <input id="vaccinated" v-model="form.vaccinated" type="checkbox" />
            <label for="vaccinated">Vacunado</label>
          </div>

          <button class="btn-submit" type="submit">Agregar mascota</button>
        </form>
      </aside>

      <main class="main-content">
        <div class="toolbar">
          <input v-model="searchQuery" type="search" placeholder="🔍 Buscar por nombre o propietario..." />
          <select v-model="speciesFilter">
            <option value="">Todas</option>
            <option>Perro</option>
            <option>Gato</option>
            <option>Ave</option>
            <option>Conejo</option>
            <option>Otro</option>
          </select>
        </div>

        <section class="pet-grid">
          <PetCard
            v-for="pet in filteredPets"
            :key="pet.id"
            :pet="pet"
            @toggle-vaccinated="toggleVaccinated"
            @delete-pet="deletePet"
          />

          <div v-if="filteredPets.length === 0" class="empty-state">
            <div class="empty-state__icon">🐕</div>
            <p class="empty-state__text">No hay mascotas registradas</p>
          </div>
        </section>
      </main>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, reactive } from 'vue'
import PetCard from './components/PetCard.vue'

const pets = ref([
  { id: 1, name: 'Firulais', species: 'Perro', age: 3, owner: 'María García', vaccinated: true },
  { id: 2, name: 'Misu', species: 'Gato', age: 5, owner: 'Carlos López', vaccinated: false },
  { id: 3, name: 'Piolín', species: 'Ave', age: 2, owner: 'Ana Martínez', vaccinated: true },
  { id: 4, name: 'Tambor', species: 'Conejo', age: 1, owner: 'Lucía Fernández', vaccinated: false },
])

const form = reactive({
  name: '',
  species: '',
  age: 0,
  owner: '',
  vaccinated: false,
})

const searchQuery = ref('')
const speciesFilter = ref('')

const filteredPets = computed(() => {
  const query = searchQuery.value.toLowerCase().trim()
  const species = speciesFilter.value

  return pets.value.filter((pet) => {
    const matchesSearch =
      !query ||
      pet.name.toLowerCase().includes(query) ||
      pet.owner.toLowerCase().includes(query)

    const matchesSpecies = !species || pet.species === species

    return matchesSearch && matchesSpecies
  })
})

function addPet() {
  if (!form.name || !form.species || !form.owner) {
    alert('Completá todos los campos obligatorios: Nombre, Especie y Propietario.')
    return
  }

  pets.value.push({
    id: Date.now(),
    name: form.name,
    species: form.species,
    age: form.age,
    owner: form.owner,
    vaccinated: form.vaccinated,
  })

  form.name = ''
  form.species = ''
  form.age = 0
  form.owner = ''
  form.vaccinated = false
}

function toggleVaccinated(id) {
  const pet = pets.value.find((p) => p.id === id)
  if (pet) {
    pet.vaccinated = !pet.vaccinated
  }
}

function deletePet(id) {
  pets.value = pets.value.filter((p) => p.id !== id)
}
</script>
