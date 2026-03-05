# Exercise 11: Lazy Loading & Performance

## Learning Objectives
- Implement lazy loading for route modules
- Use `@defer` blocks for component-level lazy loading
- Optimize change detection and bundle size

## Tasks

### Task 1: Route-Level Lazy Loading
```typescript
// app.routes.ts
export const routes: Routes = [
  { path: '', component: HomeComponent },
  {
    path: 'admin',
    loadComponent: () => import('./admin/admin.component').then(m => m.AdminComponent),
    canActivate: [authGuard],
  },
  {
    path: 'dashboard',
    loadChildren: () => import('./dashboard/dashboard.routes').then(m => m.DASHBOARD_ROUTES),
  },
];

// dashboard/dashboard.routes.ts
export const DASHBOARD_ROUTES: Routes = [
  { path: '', component: DashboardComponent },
  { path: 'analytics', component: AnalyticsComponent },
  { path: 'reports', component: ReportsComponent },
];
```

### Task 2: `@defer` Blocks (Angular 17+)
```html
<!-- Load component lazily when visible in viewport -->
@defer (on viewport) {
  <app-heavy-chart [data]="chartData" />
} @placeholder {
  <div class="skeleton">Loading chart...</div>
} @loading (minimum 500ms) {
  <app-spinner />
} @error {
  <p>Failed to load chart</p>
}

<!-- Load on interaction -->
@defer (on interaction) {
  <app-comments [postId]="post.id" />
} @placeholder {
  <button>Load Comments</button>
}

<!-- Load on idle (when browser is idle) -->
@defer (on idle) {
  <app-recommendations />
}

<!-- Load on timer -->
@defer (on timer(5000)) {
  <app-analytics-widget />
}
```

### Task 3: Change Detection Optimization
```typescript
// OnPush change detection
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>{{ title }}</h2>
    @for (item of items(); track item.id) {
      <app-item [item]="item" />
    }
  `,
})
export class OptimizedListComponent {
  // Using signals — works perfectly with OnPush
  items = input.required<Item[]>();
  title = input('Items');
}
```

### Task 4: Bundle Analysis
```bash
# Build with stats
ng build --stats-json

# Analyze bundle
npx webpack-bundle-analyzer dist/my-app/stats.json

# Build with source maps for analysis
ng build --source-map
```

### Task 5: Performance Audit
```typescript
// trackBy for ngFor (or track for @for)
@for (item of items; track item.id) {
  <app-item [item]="item" />
}

// Avoid function calls in templates
// BAD: <p>{{ getFullName() }}</p>  — recalculated every cycle
// GOOD: Use computed signals or pipes
fullName = computed(() => `${this.firstName()} ${this.lastName()}`);

// Image lazy loading
<img [src]="imageUrl" loading="lazy" />

// Virtual scrolling for large lists
import { ScrollingModule } from '@angular/cdk/scrolling';

<cdk-virtual-scroll-viewport itemSize="50" class="viewport">
  <div *cdkVirtualFor="let item of items">{{ item.name }}</div>
</cdk-virtual-scroll-viewport>
```

### Task 6: Build a Performance-Optimized App
- Lazy-loaded admin and dashboard routes
- `@defer` for heavy components (charts, maps)
- OnPush change detection throughout
- Virtual scrolling for 10,000+ item list
- Bundle size < 200KB initial load
- Lighthouse score > 90

## Key Concepts
- **Lazy loading**: Load code only when needed (routes, components)
- **`@defer`**: Template-level lazy loading with triggers
- **OnPush**: Only check when inputs change or events fire
- **Signals**: Compatible with OnPush, avoid manual `markForCheck()`
- **Tree-shaking**: Unused code removed at build time

## Success Criteria
- [ ] 3+ lazily loaded routes
- [ ] `@defer` with viewport, interaction, and timer triggers
- [ ] OnPush change detection on all components
- [ ] Virtual scrolling for large list
- [ ] Bundle analysis showing code splitting
