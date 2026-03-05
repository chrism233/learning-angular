# Exercise 01: Angular CLI & First App

## Learning Objectives
- Install and use the Angular CLI
- Understand Angular project structure
- Create and nest components
- Use standalone components (modern Angular)

## Tasks

### Task 1: Create a New Project
```bash
ng new task-tracker --routing --style=scss --standalone
cd task-tracker
ng serve
```
Visit `http://localhost:4200` — understand what you see.

### Task 2: Explore Project Structure
```
src/
├── app/
│   ├── app.component.ts       # Root component
│   ├── app.component.html     # Root template
│   ├── app.component.scss     # Root styles
│   ├── app.component.spec.ts  # Root tests
│   ├── app.config.ts          # App configuration
│   └── app.routes.ts          # Route definitions
├── assets/                     # Static files
├── index.html                  # Entry HTML
├── main.ts                     # Bootstrap
└── styles.scss                 # Global styles
```

### Task 3: Generate Components
```bash
ng generate component header
ng generate component footer
ng generate component task-list
ng generate component task-item
```

### Task 4: Standalone Component
```typescript
// task-item.component.ts
import { Component, Input } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-task-item',
  standalone: true,
  imports: [CommonModule],
  template: `
    <div class="task" [class.completed]="task.completed">
      <h3>{{ task.title }}</h3>
      <p>{{ task.description }}</p>
    </div>
  `,
})
export class TaskItemComponent {
  @Input() task!: { title: string; description: string; completed: boolean };
}
```

### Task 5: Compose Components
- Nest `task-item` inside `task-list`
- Nest `header`, `task-list`, `footer` inside `app`
- Pass data down with `@Input()`

## Key Concepts
- **Standalone components**: Modern Angular (no NgModules needed)
- **Decorator**: `@Component()` defines metadata (selector, template, styles)
- **CLI**: `ng generate` scaffolds with best practices

## Success Criteria
- [ ] Angular project created and running
- [ ] 4+ components generated and nested
- [ ] Data passed between components via `@Input()`
- [ ] Understand standalone vs NgModule approach
