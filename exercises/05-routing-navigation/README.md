# Exercise 05: Routing & Navigation

## Learning Objectives
- Configure routes with the Angular Router
- Use route parameters, query params, and guards
- Implement nested routes and lazy loading

## Tasks

### Task 1: Basic Routing
```typescript
// app.routes.ts
import { Routes } from '@angular/router';

export const routes: Routes = [
  { path: '', redirectTo: '/dashboard', pathMatch: 'full' },
  { path: 'dashboard', component: DashboardComponent },
  { path: 'tasks', component: TaskListComponent },
  { path: 'tasks/:id', component: TaskDetailComponent },
  { path: '**', component: NotFoundComponent },
];

// app.component.html
// <nav>
//   <a routerLink="/dashboard" routerLinkActive="active">Dashboard</a>
//   <a routerLink="/tasks" routerLinkActive="active">Tasks</a>
// </nav>
// <router-outlet></router-outlet>
```

### Task 2: Route Parameters
```typescript
import { Component, inject } from '@angular/core';
import { ActivatedRoute } from '@angular/router';

@Component({ /* ... */ })
export class TaskDetailComponent {
  private route = inject(ActivatedRoute);

  // Snapshot (one-time read)
  taskId = this.route.snapshot.paramMap.get('id');

  // Observable (reacts to param changes)
  taskId$ = this.route.paramMap.pipe(
    map(params => params.get('id')),
    switchMap(id => this.taskService.getTask(id!))
  );
}
```

### Task 3: Route Guards
```typescript
// auth.guard.ts
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthService } from './auth.service';

export const authGuard: CanActivateFn = () => {
  const auth = inject(AuthService);
  const router = inject(Router);

  if (auth.isAuthenticated()) {
    return true;
  }
  return router.createUrlTree(['/login']);
};

// Usage in routes
{ path: 'admin', component: AdminComponent, canActivate: [authGuard] }
```

### Task 4: Nested Routes
```typescript
export const routes: Routes = [
  {
    path: 'settings',
    component: SettingsLayoutComponent,
    children: [
      { path: '', redirectTo: 'profile', pathMatch: 'full' },
      { path: 'profile', component: ProfileSettingsComponent },
      { path: 'security', component: SecuritySettingsComponent },
      { path: 'notifications', component: NotificationSettingsComponent },
    ],
  },
];

// settings-layout.component.html
// <nav>
//   <a routerLink="profile">Profile</a>
//   <a routerLink="security">Security</a>
// </nav>
// <router-outlet></router-outlet>
```

### Task 5: Programmatic Navigation
```typescript
import { Router } from '@angular/router';

@Component({ /* ... */ })
export class TaskFormComponent {
  private router = inject(Router);

  async onSave(task: Task) {
    await this.taskService.save(task);
    this.router.navigate(['/tasks', task.id], {
      queryParams: { saved: true },
    });
  }
}
```

## Key Concepts
- **`router-outlet`**: Placeholder where routed components render
- **`routerLink`**: Declarative navigation (template)
- **`Router.navigate()`**: Programmatic navigation (code)
- **Guards**: `canActivate`, `canDeactivate`, `resolve` for route protection
- **Lazy loading**: Load route modules on demand (see Exercise 11)

## Success Criteria
- [ ] Multi-page app with 5+ routes
- [ ] Route parameters for detail views
- [ ] Auth guard protecting admin routes
- [ ] Nested routes with child `router-outlet`
- [ ] Programmatic navigation after form submit
