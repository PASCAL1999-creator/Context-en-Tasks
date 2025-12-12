# Context: Todo App

## Goal
Een Vue 3 component voor todo-beheer met add/delete functionaliteit en localStorage persistence.

## Tech Stack
- Vue 3 (Composition API)
- TypeScript (strict mode)
- Vite (build tool)
- localStorage (voor data persistence)

## Architectuur
- Single File Components (.vue)
- Composition API met `<script setup lang="ts">`
- TypeScript interfaces voor type safety
- Scoped CSS voor component styling
- Reactive state met `ref()` en `reactive()`

## Key Rules

### Vue 3 Patterns
- Gebruik Composition API, geen Options API
- Gebruik `<script setup lang="ts">` syntax
- Gebruik `ref()` voor primitives, `reactive()` voor objects
- Gebruik `computed()` voor afgeleide state
- Gebruik proper TypeScript generics: `ref<Todo[]>([])`

### TypeScript
- Geen `any` types - gebruik expliciete types
- Definieer interfaces voor alle data structures
- Gebruik `defineProps<{ ... }>` voor type-safe props
- Gebruik `defineEmits<{ ... }>` voor type-safe events

### Code Kwaliteit
- Eén component per bestand
- Scoped CSS voor alle styling
- Gebruik meaningful variable names
- v-for altijd met :key binding

### LocalStorage
- Save todos bij elke wijziging
- Load todos bij component mount
- Parse/stringify met proper error handling
