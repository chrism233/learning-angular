# Exercise 14: Enterprise Dashboard Application

## Learning Objectives
- Build a production-grade Angular application from scratch
- Apply all patterns from previous exercises
- Deploy with Docker and CI/CD

## Project: UK Financial Dashboard

### Architecture
```
Angular App (Standalone Components)
├── Shell (Header, Sidebar, Router)
├── Auth Module (Login, Guards, JWT)
├── Dashboard (Charts, KPIs, Real-time)
├── Transactions (Table, Filters, Export)
├── Settings (Profile, Preferences)
├── Shared Library (UI Components)
└── State (NgRx or Signal Store)
```

### Task 1: Project Setup
```bash
ng new uk-finance-dashboard --routing --style=scss --standalone
cd uk-finance-dashboard
ng add @angular/material
npm install @ngrx/store @ngrx/effects chart.js ng2-charts
```

### Task 2: Core Features
- **Authentication**: JWT login with route guards
- **Dashboard**: KPI cards, charts (Chart.js), recent activity
- **Transactions**: Data table with sort, filter, paginate, export CSV
- **Settings**: User profile form, theme toggle, notification preferences

### Task 3: Enterprise Patterns
- Lazy-loaded feature routes
- NgRx or Signal Store for state
- HTTP interceptors (auth, retry, cache)
- Custom pipes (currency GBP, date UK format, timeAgo)
- Responsive layout (Angular CDK BreakpointObserver)

### Task 4: Real-Time Updates
```typescript
// WebSocket or SSE for live data
import { webSocket } from 'rxjs/webSocket';

@Injectable({ providedIn: 'root' })
export class LiveDataService {
  private ws$ = webSocket<MarketUpdate>('wss://api.example.com/live');

  marketUpdates$ = this.ws$.pipe(
    retry({ delay: 3000 }),
    share(),
  );
}
```

### Task 5: Testing
- Unit tests for all services and pipes
- Component tests for key pages
- E2E tests with Cypress or Playwright

```bash
ng test --code-coverage
npx cypress run  # or npx playwright test
```

### Task 6: Docker & CI/CD
```dockerfile
# Multi-stage build
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build -- --configuration=production

FROM nginx:alpine
COPY --from=build /app/dist/uk-finance-dashboard/browser /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```

```yaml
# CI pipeline
name: Angular CI
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npm ci
      - run: npm run lint
      - run: npm test -- --watch=false --browsers=ChromeHeadless
      - run: npm run build -- --configuration=production
```

## Deliverables
- [ ] Authentication with JWT and route guards
- [ ] Dashboard with 4+ KPI cards and 2+ charts
- [ ] Transactions table with sort/filter/paginate/export
- [ ] Settings page with reactive form
- [ ] NgRx state management
- [ ] 3+ HTTP interceptors (auth, error, retry)
- [ ] Custom pipes for UK formatting
- [ ] Lazy loading for all feature routes
- [ ] Light/dark theme toggle
- [ ] 80%+ test coverage
- [ ] Dockerfile (multi-stage, nginx)
- [ ] CI/CD pipeline
- [ ] README with screenshots and architecture diagram

## Cross-References
- TypeScript → `typescript/exercises/`
- Docker → `docker/exercises/`
- CI/CD → `ci-cd/exercises/`
- System Design → `system-design/exercises/`
- API backend → `go/exercises/07-http-server` or `rust/exercises/09-http-axum`
