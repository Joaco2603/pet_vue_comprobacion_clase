# Pet Manager — Vue 3 + Vite

Aplicación CRUD simple para administrar mascotas con Vue 3, Composition API y Vite.

## Objetivo

Construir un proyecto funcional que pueda ejecutarse con:

```bash
npm install
npm run dev
```

## Stack

- Vue 3
- Composition API
- `<script setup>`
- Vite
- JavaScript

## Estructura esperada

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

## Funcionalidad principal

- Crear mascotas desde un formulario.
- Buscar por nombre de mascota o propietario.
- Filtrar por especie.
- Cambiar estado de vacunación.
- Eliminar mascotas.
- Mostrar estado vacío cuando no haya resultados.

## Modelo de datos

Cada mascota tiene:

- `id`
- `name`
- `species`
- `age`
- `owner`
- `vaccinated`

## Reglas clave

- Toda la lógica vive en `App.vue`.
- `PetCard.vue` recibe `pet` por props y emite eventos.
- La búsqueda y el filtro deben resolverse con `computed()`.
- No usar Pinia, Vue Router, TypeScript ni backend.
- No agregar librerías adicionales.

## Flujo de uso

1. Abrir la app.
2. Ver mascotas de ejemplo.
3. Agregar una nueva mascota desde el formulario.
4. Buscar y filtrar la lista.
5. Cambiar vacunación o eliminar registros.

## UI esperada

- Hero principal
- Formulario lateral
- Barra de búsqueda
- Filtros
- Grid responsive
- Tarjetas modernas
- Empty state
- Diseño completamente responsive

## Entrega

El proyecto debe quedar listo para copiar, pegar y ejecutar sin ajustes adicionales.
