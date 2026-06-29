# Contexto completo — Proyecto Vue 3 para administración de mascotas

Este repositorio debe contener un proyecto completo y funcional construido con Vue 3 + Vite, usando Composition API y `<script setup>`.

## Requisitos generales

- No usar TypeScript.
- No usar Vue Router.
- No usar Pinia.
- No usar backend.
- No usar librerías adicionales.
- Todo debe funcionar únicamente con Vue.
- La estructura debe seguir el patrón típico de un proyecto Vite.

## Estructura de archivos obligatoria

```text
src/
├── App.vue
├── main.js
├── assets/
│   ├── base.css
│   └── main.css
└── components/
    └── PetCard.vue
```

## Diseño solicitado

Mantener un estilo moderno con estos elementos:

- Hero principal
- Formulario lateral
- Barra de búsqueda
- Filtros
- Grid responsive
- Tarjetas modernas
- Estados de vacunación
- Empty state
- Responsive completo

El diseño puede mejorarse si eso ayuda a la claridad visual o a la usabilidad.

## Funcionalidad

La aplicación administra mascotas.

Cada mascota contiene:

- `id`
- `name`
- `species`
- `age`
- `owner`
- `vaccinated`

El proyecto debe iniciar con varias mascotas de ejemplo.

## Formulario

Campos:

- Nombre
- Especie
- Edad
- Propietario
- Vacunado

Botón:

- Agregar mascota

Validación al presionar:

- Nombre obligatorio
- Especie obligatoria
- Propietario obligatorio

Si falta alguno:

- Mostrar `alert()`

Si todo es correcto:

- Agregar la mascota al arreglo.
- Generar `id` con `Date.now()`.
- Limpiar completamente el formulario.

## Búsqueda

Agregar un input para buscar por:

- Nombre de mascota
- Nombre del propietario

Debe actualizar automáticamente usando `computed()`.

## Filtro

Agregar un select con estas opciones:

- Todas
- Perro
- Gato
- Ave
- Conejo
- Otro

Debe combinarse con la búsqueda y resolverse también con `computed()`.

## PetCard.vue

Debe ser un componente independiente.

Props:

- `pet`

Debe usar:

- `defineProps()`
- `defineEmits()`

Eventos:

- `toggle-vaccinated`
- `delete-pet`

## Tarjeta

Debe mostrar:

- Emoji según especie
- Nombre
- Especie
- Edad
- Propietario
- Estado vacunado

Botones:

- Cambiar estado
- Eliminar

Al presionar:

- `emit("toggle-vaccinated", pet.id)`
- `emit("delete-pet", pet.id)`

## Emoji por especie

Crear un computed llamado `petIcon`:

- Perro → 🐶
- Gato → 🐱
- Ave → 🦜
- Conejo → 🐰
- Otro → 🐾

## App.vue

Debe contener toda la lógica:

- `ref()`
- `computed()`
- `addPet()`
- `toggleVaccinated()`
- `deletePet()`
- `filteredPets`

La vista principal escucha:

- `@toggle-vaccinated`
- `@delete-pet`

## Empty state

Si no existen mascotas visibles:

- Mostrar una ilustración simple.
- Mostrar el texto: `No hay mascotas registradas`

## CSS

Separar los estilos correctamente:

### `assets/base.css`
- Variables globales
- Reset
- Tipografía

### `assets/main.css`
- Layout general
- Grid
- App.vue

### `App.vue`
- Solo estilos propios del layout principal

### `PetCard.vue`
- Solo estilos propios de la tarjeta

Usar `scoped` donde corresponda.

## Buenas prácticas

- Usar Composition API.
- No usar Options API.
- No duplicar lógica.
- No mezclar estilos globales con locales.
- Código limpio.
- Nombres descriptivos.
- Comentarios solo cuando aporten valor real.

## Resultado esperado

Un proyecto Vue completamente funcional, listo para ejecutar con:

```bash
npm install
npm run dev
```

Y con el contenido completo preparado para:

- `main.js`
- `App.vue`
- `components/PetCard.vue`
- `assets/base.css`
- `assets/main.css`
