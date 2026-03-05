# Exercise 02: Components & Templates

## Learning Objectives
- Master component lifecycle hooks
- Use template syntax: interpolation, property/event binding
- Communicate between parent and child components
- Use content projection (ng-content)

## Tasks

### Task 1: Component Lifecycle
```typescript
import { Component, OnInit, OnDestroy, OnChanges, SimpleChanges, Input } from '@angular/core';

@Component({
  selector: 'app-lifecycle-demo',
  standalone: true,
  template: `<p>Check the console for lifecycle events</p>`,
})
export class LifecycleDemoComponent implements OnInit, OnChanges, OnDestroy {
  @Input() data!: string;

  ngOnChanges(changes: SimpleChanges) {
    console.log('ngOnChanges', changes);
  }

  ngOnInit() {
    console.log('ngOnInit — component initialized');
  }

  ngOnDestroy() {
    console.log('ngOnDestroy — cleanup subscriptions here');
  }
}
```

### Task 2: Template Syntax
```html
<!-- Interpolation -->
<h1>{{ title }}</h1>
<p>{{ getFullName() }}</p>

<!-- Property binding -->
<img [src]="imageUrl" [alt]="imageAlt">
<button [disabled]="isLoading">Submit</button>

<!-- Event binding -->
<button (click)="handleClick()">Click me</button>
<input (input)="onInput($event)">
<form (submit)="onSubmit($event)">

<!-- Two-way binding -->
<input [(ngModel)]="searchTerm">

<!-- Template reference variables -->
<input #nameInput>
<button (click)="greet(nameInput.value)">Greet</button>
```

### Task 3: Parent ↔ Child Communication
```typescript
// Child component
@Component({
  selector: 'app-task-card',
  template: `
    <div class="card">
      <h3>{{ task.title }}</h3>
      <button (click)="onDelete()">Delete</button>
    </div>
  `,
})
export class TaskCardComponent {
  @Input() task!: Task;
  @Output() delete = new EventEmitter<number>();

  onDelete() {
    this.delete.emit(this.task.id);
  }
}

// Parent template
// <app-task-card 
//   *ngFor="let task of tasks" 
//   [task]="task" 
//   (delete)="removeTask($event)">
// </app-task-card>
```

### Task 4: Content Projection
```typescript
@Component({
  selector: 'app-card',
  template: `
    <div class="card">
      <div class="card-header">
        <ng-content select="[card-title]"></ng-content>
      </div>
      <div class="card-body">
        <ng-content></ng-content>
      </div>
      <div class="card-footer">
        <ng-content select="[card-actions]"></ng-content>
      </div>
    </div>
  `,
})
export class CardComponent {}

// Usage:
// <app-card>
//   <h2 card-title>My Card</h2>
//   <p>Card content goes here</p>
//   <button card-actions>Save</button>
// </app-card>
```

### Task 5: Build a Task Board
- Header with stats (total, completed, pending)
- Task cards with edit/delete
- Add task form
- All communication via `@Input`/`@Output`

## Key Concepts
- **@Input()**: Data flows down (parent → child)
- **@Output()**: Events flow up (child → parent)
- **ng-content**: Slot-based content projection (like React children)
- **Lifecycle hooks**: `OnInit` > `OnChanges` > `OnDestroy` (most common)

## Success Criteria
- [ ] All lifecycle hooks demonstrated with console logs
- [ ] Two-way binding with `[(ngModel)]`
- [ ] Parent → child data flow and child → parent events
- [ ] Content projection with named slots
- [ ] Task board with full CRUD communication
