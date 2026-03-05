# Exercise 07: HTTP Client & API Integration

## Learning Objectives
- Use Angular's HttpClient for REST API calls
- Implement interceptors for auth, logging, and error handling
- Handle loading states and errors gracefully

## Tasks

### Task 1: HttpClient CRUD
```typescript
import { Injectable, inject } from '@angular/core';
import { HttpClient, HttpParams } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class TaskApiService {
  private http = inject(HttpClient);
  private baseUrl = 'https://jsonplaceholder.typicode.com/todos';

  getAll(page = 1, limit = 20): Observable<Task[]> {
    const params = new HttpParams()
      .set('_page', page)
      .set('_limit', limit);
    return this.http.get<Task[]>(this.baseUrl, { params });
  }

  getById(id: number): Observable<Task> {
    return this.http.get<Task>(`${this.baseUrl}/${id}`);
  }

  create(task: Partial<Task>): Observable<Task> {
    return this.http.post<Task>(this.baseUrl, task);
  }

  update(id: number, task: Partial<Task>): Observable<Task> {
    return this.http.put<Task>(`${this.baseUrl}/${id}`, task);
  }

  delete(id: number): Observable<void> {
    return this.http.delete<void>(`${this.baseUrl}/${id}`);
  }
}
```

### Task 2: Auth Interceptor (Functional)
```typescript
// auth.interceptor.ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const authService = inject(AuthService);
  const token = authService.getToken();

  if (token) {
    const cloned = req.clone({
      setHeaders: { Authorization: `Bearer ${token}` },
    });
    return next(cloned);
  }
  return next(req);
};

// Register in app.config.ts
import { provideHttpClient, withInterceptors } from '@angular/common/http';

export const appConfig = {
  providers: [
    provideHttpClient(withInterceptors([authInterceptor])),
  ],
};
```

### Task 3: Error Interceptor
```typescript
import { HttpInterceptorFn, HttpErrorResponse } from '@angular/common/http';
import { catchError, throwError } from 'rxjs';

export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  return next(req).pipe(
    catchError((error: HttpErrorResponse) => {
      let message = 'An error occurred';
      switch (error.status) {
        case 401: message = 'Unauthorized — please log in'; break;
        case 403: message = 'Forbidden — insufficient permissions'; break;
        case 404: message = 'Resource not found'; break;
        case 500: message = 'Server error — please try again later'; break;
      }
      console.error(message, error);
      return throwError(() => new Error(message));
    })
  );
};
```

### Task 4: Loading States
```typescript
@Component({
  template: `
    @if (loading()) {
      <app-spinner />
    } @else if (error()) {
      <div class="error">{{ error() }}</div>
      <button (click)="retry()">Retry</button>
    } @else {
      @for (task of tasks(); track task.id) {
        <app-task-card [task]="task" />
      }
    }
  `,
})
export class TaskListComponent {
  private api = inject(TaskApiService);
  
  tasks = signal<Task[]>([]);
  loading = signal(true);
  error = signal<string | null>(null);

  constructor() {
    this.loadTasks();
  }

  loadTasks() {
    this.loading.set(true);
    this.error.set(null);
    this.api.getAll().subscribe({
      next: (tasks) => { this.tasks.set(tasks); this.loading.set(false); },
      error: (err) => { this.error.set(err.message); this.loading.set(false); },
    });
  }

  retry() { this.loadTasks(); }
}
```

### Task 5: Build a Dashboard with API Data
- Fetch tasks from JSONPlaceholder API
- Auth interceptor adding token to all requests
- Error interceptor with toast notifications
- Loading spinners during fetches
- Pagination with query params

## Key Concepts
- **HttpClient**: Observable-based HTTP (not Promise-based like fetch)
- **Interceptors**: Middleware for all HTTP requests/responses
- **Functional interceptors**: Modern pattern (Angular 15+), no classes needed
- **Error handling**: Centralized via interceptor, per-component via `catchError`

## Success Criteria
- [ ] CRUD operations against REST API
- [ ] Auth interceptor adding Bearer token
- [ ] Error interceptor with user-friendly messages
- [ ] Loading/error/success states in components
- [ ] Paginated data fetching
