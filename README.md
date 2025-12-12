# Vue 3 Todo App - Agentic Coding Exercise

Een Vue 3 todo applicatie gebouwd met **Agentic Coding** principes: gebruik makend van `context.md` en `tasks.md` voor gestructureerde AI-assisted development.

## 🎯 Wat is dit project?

Dit is een leeropdracht over **Agentic Coding** - een werkwijze waarbij je met AI samenwerkt via gedeelde context bestanden in plaats van losse prompts. Het resultaat is een functionele todo app met add/delete functionaliteit en localStorage persistence.

## 📚 Agentic Coding Bestanden

### 📄 [context.md](./context.md)
Het "denkgeheugen" van het project. Bevat:
- Project doel en scope
- Tech stack en architectuur
- Key rules en best practices
- Vue 3 en TypeScript patterns

**Gebruik:** Lees dit eerst voordat je aan het project werkt. De AI gebruikt dit om consistente code te genereren.

### 📋 [tasks.md](./tasks.md)
De stappenlijst voor development. Bevat:
- 35 kleine, testbare taken
- Logische volgorde (types → state → components → styling → testing)
- Duidelijke acceptance criteria per taak

**Gebruik:** Werk taken af in volgorde. Markeer voltooide taken met ✅.

## 🚀 Quick Start

```bash
# Installeer dependencies
npm install

# Start development server
npm run dev

# Build voor productie
npm run build
```

De app draait op [http://localhost:5173/](http://localhost:5173/)

## 🛠️ Tech Stack

- **Vue 3** - Progressive JavaScript framework
- **TypeScript** - Type safety en betere DX
- **Vite** - Snelle build tool en dev server
- **Composition API** - Modern Vue 3 pattern met `<script setup>`
- **localStorage** - Client-side data persistence

## 📖 Hoe te werken met dit project

### Als student (leren):
1. Lees [context.md](./context.md) om de regels te begrijpen
2. Open [tasks.md](./tasks.md) en begin bij de eerste taak
3. Gebruik AI (GitHub Copilot/Claude) om taken uit te voeren
4. Review en test elke taak voordat je naar de volgende gaat
5. Markeer voltooide taken met ✅

### Met AI tools:
```
# Voorbeeld prompt voor AI:
"Voer task 1 uit uit tasks.md. 
Volg de regels in context.md."
```

De AI heeft automatisch toegang tot beide bestanden en genereert consistente code.

## 🎓 Wat leer je?

- ✅ Hoe je AI stuurt met context bestanden
- ✅ Vue 3 Composition API en TypeScript patterns
- ✅ Component architectuur en state management
- ✅ localStorage voor data persistence
- ✅ Kleine, testbare taken definiëren
- ✅ Code review en quality control

## 📁 Project Structuur

```
todo-app/
├── context.md              # Project context en regels
├── tasks.md                # Development taken
├── src/
│   ├── components/         # Vue componenten
│   │   ├── TodoApp.vue     # Main component
│   │   └── TodoList.vue    # List component
│   ├── composables/        # Reusable logic
│   │   └── useTodos.ts     # Todo state & methods
│   ├── types/              # TypeScript interfaces
│   │   └── todo.ts         # Todo type definition
│   └── App.vue             # Root component
└── package.json
```

## ✨ Features (na voltooiing)

- ✅ Todo's toevoegen met input validatie
- ✅ Todo's verwijderen
- ✅ Todo status togglen (completed/active)
- ✅ localStorage persistence (blijft na refresh)
- ✅ TypeScript type safety
- ✅ Responsive styling

## 🤝 Contributing

Dit is een leeropdracht. Experimenteer, breek dingen, leer ervan!

Bonus uitdagingen (zie tasks.md):
- "Clear completed" functionaliteit
- Todo counter
- Filter buttons (All/Active/Completed)

## 📝 License

MIT - Vrij te gebruiken voor educatieve doeleinden
