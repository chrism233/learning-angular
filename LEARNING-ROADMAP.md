# Angular Learning Roadmap

## Overview

**Goal**: Master Angular for UK enterprise development — banking, government, and large-scale apps.

**Timeline**: 8-10 weeks | **Exercises**: 14 | **Estimated Hours**: 70-90

Angular dominates UK enterprise frontend: banking portals (Barclays, NatWest), government services (HMRC, DWP), and healthcare (NHS Digital). Unlike React's library approach, Angular is a full framework with opinionated structure — exactly what large teams need.

## Why Angular for Staff Engineers

```
React = Library (bring your own router, state, etc.)
Angular = Framework (batteries included, opinionated)

UK Enterprise loves Angular because:
├── Strong typing (TypeScript-first since v2)
├── Dependency injection (testable, modular)
├── Opinionated structure (consistent across large teams)
├── RxJS built-in (reactive patterns for real-time data)
├── CLI tooling (scaffolding, testing, building)
└── Long-term support (Google backs it, 6-month release cycle)
```

## Prerequisites

- HTML, CSS fundamentals
- TypeScript basics (see `typescript/LEARNING-ROADMAP.md`)
- npm/Node.js installed
- VS Code with Angular Language Service extension

## Phase 1: Angular Fundamentals (Weeks 1-3)

### Week 1: Project Setup & Components
| Exercise | Topic | Hours |
|----------|-------|-------|
| 01 | Angular CLI & First App | 4-5 |
| 02 | Components & Templates | 5-6 |
| 03 | Data Binding & Directives | 5-6 |

### Week 2: Services & Routing
| Exercise | Topic | Hours |
|----------|-------|-------|
| 04 | Services & Dependency Injection | 5-6 |
| 05 | Routing & Navigation | 5-6 |

### Week 3: Forms & HTTP
| Exercise | Topic | Hours |
|----------|-------|-------|
| 06 | Reactive Forms & Validation | 5-6 |
| 07 | HTTP Client & API Integration | 5-6 |

**Checkpoint**: Build a CRUD app with routing, forms, and API calls.

## Phase 2: Intermediate Angular (Weeks 4-6)

### Week 4: State & Reactivity
| Exercise | Topic | Hours |
|----------|-------|-------|
| 08 | RxJS & Reactive Patterns | 6-7 |
| 09 | State Management (NgRx) | 6-7 |

### Week 5: Advanced Patterns
| Exercise | Topic | Hours |
|----------|-------|-------|
| 10 | Pipes, Interceptors & Guards | 5-6 |
| 11 | Lazy Loading & Performance | 5-6 |

### Week 6: Testing
| Exercise | Topic | Hours |
|----------|-------|-------|
| 12 | Unit Testing (Jasmine/Karma + Jest) | 5-6 |

**Checkpoint**: Full app with state management, lazy loading, auth guards, and test suite.

## Phase 3: Production Angular (Weeks 7-10)

### Week 7-8: Enterprise Patterns
| Exercise | Topic | Hours |
|----------|-------|-------|
| 13 | Component Libraries & Design Systems | 6-7 |

### Week 9-10: Complete Project
| Exercise | Topic | Hours |
|----------|-------|-------|
| 14 | Enterprise Dashboard Application | 8-10 |

**Checkpoint**: Production-ready enterprise app with CI/CD, tests, and documentation.

## Angular Signals (v16+) — The Future

Angular is moving from RxJS-heavy patterns to Signals for simpler reactivity:
```typescript
// Old way (RxJS)
count$ = new BehaviorSubject(0);

// New way (Signals) — Angular 16+
count = signal(0);
doubled = computed(() => this.count() * 2);

effect(() => {
  console.log(`Count changed: ${this.count()}`);
});
```
Exercises cover both approaches — Signals for new code, RxJS for existing codebases.

## Connection to Other Paths

| Path | Connection |
|------|-----------|
| TypeScript | Angular is TypeScript-first — complete TS path first or in parallel |
| Next.js | Compare Angular SSR vs Next.js SSR |
| System Design | Angular for frontend in system design exercises |
| gRPC | Angular + gRPC-Web for high-performance APIs |
| Docker | Containerize Angular apps with multi-stage builds |
| CI/CD | Angular build pipelines, Nx monorepo |
| Observability | Frontend monitoring, error tracking |

## Resources

### Official
- [Angular.dev](https://angular.dev) — Official docs (new site)
- [Angular CLI Reference](https://angular.dev/cli)
- [Angular Update Guide](https://angular.dev/update-guide)

### Books
- **Angular Development with TypeScript** — Fain & Moiseev
- **Ng-Book: The Complete Guide to Angular** — Lerner et al.

### UK-Specific
- Many UK gov projects use Angular (check gov.uk design system)
- UK banking frontends commonly Angular + Angular Material
- NHS Digital uses Angular for patient-facing services

## Getting Started

```bash
# Install Angular CLI
npm install -g @angular/cli

# Create new project
ng new my-app --routing --style=scss --standalone

# Start development server
cd my-app
ng serve

# Open http://localhost:4200
```
