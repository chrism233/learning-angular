# Exercise 04: Services & Dependency Injection

## Learning Objectives
- Create and inject services
- Understand Angular's hierarchical DI system
- Use `inject()` function (modern pattern)
- Share state between components via services

## Tasks

### Task 1: Create a Service
```typescript
// task.service.ts
import { Injectable, signal, computed } from '@angular/core';

export interface Task {
  id: number;
  title: string;
  completed: boolean;
}

@Injectable({ providedIn: 'root' })
export class TaskService {
  private tasks = signal<Task[]>([
    { id: 1, title: 'Learn Angular', completed: false },
    { id: 2, title: 'Build a project', completed: false },
  ]);

  allTasks = computed(() => this.tasks());
  completedCount = computed(() => this.tasks().filter(t => t.completed).length);

  addTask(title: string) {
    this.tasks.update(tasks => [
      ...tasks,
      { id: Date.now(), title, completed: false }
    ]);
  }

  toggleTask(id: number) {
    this.tasks.update(tasks =>
      tasks.map(t => t.id === id ? { ...t, completed: !t.completed } : t)
    );
  }

  deleteTask(id: number) {
    this.tasks.update(tasks => tasks.filter(t => t.id !== id));
  }
}
```

### Task 2: Inject with `inject()` (Modern)
```typescript
import { Component, inject } from '@angular/core';
import { TaskService } from './task.service';

@Component({
  selector: 'app-task-list',
  standalone: true,
  template: `
    @for (task of taskService.allTasks(); track task.id) {
      <div (click)="taskService.toggleTask(task.id)">
        {{ task.title }} {{ task.completed ? '✓' : '' }}
      </div>
    }
    <p>Completed: {{ taskService.completedCount() }}</p>
  `,
})
export class TaskListComponent {
  taskService = inject(TaskService);
}
```

### Task 3: Inject with Constructor (Classic)
```typescript
@Component({ /* ... */ })
export class TaskListComponent {
  constructor(private taskService: TaskService) {}
}
```

### Task 4: HTTP Service
```typescript
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class ApiService {
  private http = inject(HttpClient);
  private baseUrl = '/api';

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>(`${this.baseUrl}/users`);
  }

  createUser(user: Partial<User>): Observable<User> {
    return this.http.post<User>(`${this.baseUrl}/users`, user);
  }
}
```

### Task 5: DI Hierarchy
```typescript
// Component-level provider (new instance per component)
@Component({
  providers: [TaskService],  // Each component gets its own instance
})
export class IsolatedComponent { }

// Root-level (singleton) — default with providedIn: 'root'
@Injectable({ providedIn: 'root' })
export class SingletonService { }
```

## Key Concepts
- **`@Injectable({ providedIn: 'root' })`**: Singleton service, tree-shakable
- **`inject()` function**: Modern DI (Angular 14+), works in constructors and field initializers
- **Hierarchical injector**: Component-level providers create separate instances
- **Services = shared state**: Components communicate through injected services

## Success Criteria
- [ ] Service with CRUD operations
- [ ] Modern `inject()` and classic constructor injection
- [ ] Shared state between 3+ components via service
- [ ] HTTP service with typed responses
- [ ] Understand singleton vs component-scoped providers
