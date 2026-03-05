# Exercise 10: Pipes, Interceptors & Guards

## Learning Objectives
- Create custom pipes for data transformation
- Implement advanced interceptor patterns
- Build functional route guards

## Tasks

### Task 1: Built-in Pipes
```html
<!-- Date pipe (UK format) -->
<p>{{ today | date:'dd/MM/yyyy' }}</p>
<p>{{ today | date:'EEEE, d MMMM y' }}</p>

<!-- Currency pipe (GBP) -->
<p>{{ price | currency:'GBP':'symbol':'1.2-2' }}</p>

<!-- Async pipe (auto-subscribe) -->
<p>{{ data$ | async }}</p>

<!-- JSON pipe (debugging) -->
<pre>{{ complexObject | json }}</pre>

<!-- titlecase, uppercase, lowercase -->
<p>{{ name | titlecase }}</p>
```

### Task 2: Custom Pipes
```typescript
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({ name: 'timeAgo', standalone: true })
export class TimeAgoPipe implements PipeTransform {
  transform(date: Date | string): string {
    const seconds = Math.floor((Date.now() - new Date(date).getTime()) / 1000);
    if (seconds < 60) return 'just now';
    if (seconds < 3600) return `${Math.floor(seconds / 60)}m ago`;
    if (seconds < 86400) return `${Math.floor(seconds / 3600)}h ago`;
    return `${Math.floor(seconds / 86400)}d ago`;
  }
}

// Usage: <p>{{ task.createdAt | timeAgo }}</p>

@Pipe({ name: 'filterBy', standalone: true, pure: true })
export class FilterByPipe implements PipeTransform {
  transform<T>(items: T[], field: keyof T, value: any): T[] {
    return items.filter(item => item[field] === value);
  }
}

// Usage: <div *ngFor="let task of tasks | filterBy:'status':'active'">
```

### Task 3: Advanced Interceptors
```typescript
// Retry interceptor
import { HttpInterceptorFn } from '@angular/common/http';
import { retry, timer } from 'rxjs';

export const retryInterceptor: HttpInterceptorFn = (req, next) => {
  return next(req).pipe(
    retry({
      count: 3,
      delay: (error, retryCount) => {
        if (error.status === 429) {
          return timer(retryCount * 1000); // Exponential backoff
        }
        throw error; // Don't retry other errors
      },
    })
  );
};

// Cache interceptor
const cache = new Map<string, { data: any; timestamp: number }>();

export const cacheInterceptor: HttpInterceptorFn = (req, next) => {
  if (req.method !== 'GET') return next(req);
  
  const cached = cache.get(req.urlWithParams);
  const ttl = 60000; // 1 minute
  
  if (cached && Date.now() - cached.timestamp < ttl) {
    return of(new HttpResponse({ body: cached.data }));
  }
  
  return next(req).pipe(
    tap(event => {
      if (event instanceof HttpResponse) {
        cache.set(req.urlWithParams, { data: event.body, timestamp: Date.now() });
      }
    })
  );
};
```

### Task 4: Advanced Guards
```typescript
// Role-based guard
export const roleGuard: CanActivateFn = (route) => {
  const auth = inject(AuthService);
  const requiredRole = route.data['role'] as string;
  return auth.hasRole(requiredRole);
};

// Unsaved changes guard
export const unsavedChangesGuard: CanDeactivateFn<{ hasUnsavedChanges: () => boolean }> = 
  (component) => {
    if (component.hasUnsavedChanges()) {
      return confirm('You have unsaved changes. Leave anyway?');
    }
    return true;
  };

// Route config
{
  path: 'admin',
  component: AdminComponent,
  canActivate: [authGuard, roleGuard],
  data: { role: 'admin' },
  canDeactivate: [unsavedChangesGuard],
}
```

### Task 5: Build a Complete App Shell
- Custom `timeAgo` and `currency` pipes
- Auth + retry + cache interceptors (chained)
- Role-based guards (admin, editor, viewer)
- Unsaved changes guard on form pages

## Key Concepts
- **Pure pipes**: Only recalculated when input reference changes (default)
- **Impure pipes**: Recalculated on every change detection cycle
- **Interceptor chain**: Execute in order registered, response in reverse
- **Functional guards**: Modern pattern (Angular 15+), replaces class-based guards

## Success Criteria
- [ ] Custom pipes: timeAgo, filterBy, UK currency
- [ ] Retry interceptor with exponential backoff
- [ ] HTTP cache interceptor with TTL
- [ ] Role-based route guard
- [ ] Unsaved changes guard on form routes
