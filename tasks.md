# Tasks

## Setup & Types
🔲 Maak `src/types/todo.ts` met Todo interface (id: string, text: string, completed: boolean)
🔲 Maak `src/composables/useTodos.ts` bestand voor todo logic

## Core State & Methods
🔲 Implementeer reactive todos state met `ref<Todo[]>([])`
🔲 Implementeer `addTodo(text: string)` method met unique id generatie
🔲 Implementeer `removeTodo(id: string)` method met filter logic
🔲 Implementeer `toggleTodo(id: string)` method voor completed status

## LocalStorage Persistence
🔲 Maak `loadTodos()` functie die localStorage leest met try-catch
🔲 Maak `saveTodos()` functie die todos naar localStorage schrijft
🔲 Roep `loadTodos()` aan bij composable initialization
🔲 Roep `saveTodos()` aan in elke mutatie method (add, remove, toggle)

## Components - TodoApp
🔲 Maak `src/components/TodoApp.vue` met basis template en script setup
🔲 Import en gebruik `useTodos` composable in TodoApp
🔲 Voeg input field toe met `v-model` voor nieuwe todo text
🔲 Voeg "Add Todo" button toe met `@click` naar `addTodo` method
🔲 Voeg validatie toe: disable button als input leeg is

## Components - TodoList
🔲 Maak `src/components/TodoList.vue` met props interface
🔲 Definieer props: `todos: Todo[]` met `defineProps<{ ... }>`
🔲 Definieer emits: `toggle` en `remove` met `defineEmits<{ ... }>`
🔲 Implementeer `v-for` rendering met `:key="todo.id"`
🔲 Voeg checkbox toe met `@change` naar `toggle` emit
🔲 Voeg delete button toe met `@click` naar `remove` emit
🔲 Toon "No todos yet" message als array leeg is

## Styling
🔲 Style TodoApp: container met max-width, centered, padding
🔲 Style input field: full width, padding, border, focus state
🔲 Style add button: primary color, hover effect, disabled state
🔲 Style todo items: flexbox layout, padding, border-bottom
🔲 Style checkbox: custom styling voor beter UX
🔲 Style delete button: rode hover, rechts uitgelijnd
🔲 Voeg line-through toe voor completed todos

## Integration & Testing
🔲 Import TodoApp in `App.vue` en render component
🔲 Test: voeg 3 todos toe, check of ze in lijst verschijnen
🔲 Test: toggle todo completed status, check visuele feedback
🔲 Test: verwijder todo, check of deze verdwijnt
🔲 Test: refresh pagina, check of todos blijven bestaan (localStorage)
🔲 Test: lege input, check of button disabled is

## Bonus (optioneel)
🔲 Voeg "Clear completed" button toe
🔲 Voeg todo counter toe (X of Y completed)
🔲 Voeg filter buttons toe (All / Active / Completed)
