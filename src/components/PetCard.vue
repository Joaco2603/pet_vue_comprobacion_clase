<template>
  <article class="pet-card">
    <div class="pet-card__header">
      <span class="pet-card__icon">{{ petIcon }}</span>
      <span :class="['pet-card__badge', pet.vaccinated ? 'pet-card__badge--vaccinated' : 'pet-card__badge--pending']">
        {{ pet.vaccinated ? 'Vacunado' : 'Pendiente' }}
      </span>
    </div>

    <h3 class="pet-card__name">{{ pet.name }}</h3>

    <ul class="pet-card__details">
      <li><strong>Especie:</strong> {{ pet.species }}</li>
      <li><strong>Edad:</strong> {{ pet.age }} años</li>
      <li><strong>Propietario:</strong> {{ pet.owner }}</li>
    </ul>

    <div class="pet-card__actions">
      <button class="pet-card__btn pet-card__btn--toggle" @click="$emit('toggle-vaccinated', pet.id)">
        {{ pet.vaccinated ? 'Desmarcar' : 'Vacunar' }}
      </button>
      <button class="pet-card__btn pet-card__btn--delete" @click="$emit('delete-pet', pet.id)">
        Eliminar
      </button>
    </div>
  </article>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  pet: {
    type: Object,
    required: true,
  },
})

defineEmits(['toggle-vaccinated', 'delete-pet'])

const speciesIcons = {
  Perro: '🐶',
  Gato: '🐱',
  Ave: '🦜',
  Conejo: '🐰',
  Otro: '🐾',
}

const petIcon = computed(() => speciesIcons[props.pet.species] || '🐾')
</script>

<style scoped>
.pet-card {
  background: var(--color-surface);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-sm);
  padding: 1.25rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  transition: box-shadow 0.2s, transform 0.2s;
}

.pet-card:hover {
  box-shadow: var(--shadow-md);
  transform: translateY(-2px);
}

.pet-card__header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.pet-card__icon {
  font-size: 2.2rem;
}

.pet-card__badge {
  font-size: 0.7rem;
  font-weight: 700;
  padding: 0.25rem 0.6rem;
  border-radius: 999px;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

.pet-card__badge--vaccinated {
  background: rgb(34 197 94 / 0.12);
  color: var(--color-success);
}

.pet-card__badge--pending {
  background: rgb(245 158 11 / 0.12);
  color: var(--color-warning);
}

.pet-card__name {
  font-size: 1.2rem;
  font-weight: 700;
}

.pet-card__details {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
  font-size: 0.88rem;
  color: var(--color-text-muted);
}

.pet-card__details strong {
  color: var(--color-text);
  font-weight: 600;
}

.pet-card__actions {
  display: flex;
  gap: 0.5rem;
  margin-top: 0.25rem;
}

.pet-card__btn {
  flex: 1;
  padding: 0.45rem 0.75rem;
  border-radius: var(--radius-sm);
  font-size: 0.82rem;
  font-weight: 600;
  transition: background 0.2s;
}

.pet-card__btn--toggle {
  background: var(--color-primary);
  color: #fff;
}

.pet-card__btn--toggle:hover {
  background: var(--color-primary-dark);
}

.pet-card__btn--delete {
  background: rgb(239 68 68 / 0.1);
  color: var(--color-danger);
}

.pet-card__btn--delete:hover {
  background: rgb(239 68 68 / 0.2);
}
</style>
