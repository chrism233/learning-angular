# Exercise 09: State Management (NgRx)

## Learning Objectives
- Implement Redux-style state management with NgRx
- Understand Actions, Reducers, Selectors, and Effects
- Compare NgRx with signal-based state management

## Tasks

### Task 1: NgRx Setup
```bash
ng add @ngrx/store @ngrx/effects @ngrx/store-devtools
```

### Task 2: Actions
```typescript
// task.actions.ts
import { createActionGroup, props, emptyProps } from '@ngrx/store';

export const TaskActions = createActionGroup({
  source: 'Tasks',
  events: {
    'Load Tasks': emptyProps(),
    'Load Tasks Success': props<{ tasks: Task[] }>(),
    'Load Tasks Failure': props<{ error: string }>(),
    'Add Task': props<{ title: string }>(),
    'Toggle Task': props<{ id: number }>(),
    'Delete Task': props<{ id: number }>(),
  },
});
```

### Task 3: Reducer
```typescript
// task.reducer.ts
import { createReducer, on } from '@ngrx/store';
import { TaskActions } from './task.actions';

export interface TaskState {
  tasks: Task[];
  loading: boolean;
  error: string | null;
}

const initialState: TaskState = {
  tasks: [],
  loading: false,
  error: null,
};

export const taskReducer = createReducer(
  initialState,
  on(TaskActions.loadTasks, (state) => ({ ...state, loading: true, error: null })),
  on(TaskActions.loadTasksSuccess, (state, { tasks }) => ({ ...state, tasks, loading: false })),
  on(TaskActions.loadTasksFailure, (state, { error }) => ({ ...state, error, loading: false })),
  on(TaskActions.toggleTask, (state, { id }) => ({
    ...state,
    tasks: state.tasks.map(t => t.id === id ? { ...t, completed: !t.completed } : t),
  })),
  on(TaskActions.deleteTask, (state, { id }) => ({
    ...state,
    tasks: state.tasks.filter(t => t.id !== id),
  })),
);
```

### Task 4: Selectors
```typescript
// task.selectors.ts
import { createFeatureSelector, createSelector } from '@ngrx/store';
import { TaskState } from './task.reducer';

export const selectTaskState = createFeatureSelector<TaskState>('tasks');
export const selectAllTasks = createSelector(selectTaskState, s => s.tasks);
export const selectLoading = createSelector(selectTaskState, s => s.loading);
export const selectCompletedTasks = createSelector(selectAllTasks, tasks => tasks.filter(t => t.completed));
export const selectTaskCount = createSelector(selectAllTasks, tasks => tasks.length);
```

### Task 5: Effects (Side Effects)
```typescript
// task.effects.ts
import { Injectable, inject } from '@angular/core';
import { Actions, createEffect, ofType } from '@ngrx/effects';
import { switchMap, map, catchError, of } from 'rxjs';

@Injectable()
export class TaskEffects {
  private actions$ = inject(Actions);
  private api = inject(TaskApiService);

  loadTasks$ = createEffect(() =>
    this.actions$.pipe(
      ofType(TaskActions.loadTasks),
      switchMap(() =>
        this.api.getAll().pipe(
          map(tasks => TaskActions.loadTasksSuccess({ tasks })),
          catchError(error => of(TaskActions.loadTasksFailure({ error: error.message })))
        )
      )
    )
  );
}
```

### Task 6: Component Integration
```typescript
@Component({
  template: `
    @if (loading$ | async) {
      <app-spinner />
    }
    @for (task of tasks$ | async; track task.id) {
      <app-task-card 
        [task]="task"
        (toggle)="onToggle($event)"
        (delete)="onDelete($event)" />
    }
  `,
})
export class TaskListComponent {
  private store = inject(Store);

  tasks$ = this.store.select(selectAllTasks);
  loading$ = this.store.select(selectLoading);

  constructor() {
    this.store.dispatch(TaskActions.loadTasks());
  }

  onToggle(id: number) {
    this.store.dispatch(TaskActions.toggleTask({ id }));
  }

  onDelete(id: number) {
    this.store.dispatch(TaskActions.deleteTask({ id }));
  }
}
```

### Task 7: Compare with Signal Store
```typescript
// NgRx Signal Store (lightweight alternative)
import { signalStore, withState, withComputed, withMethods, patchState } from '@ngrx/signals';

export const TaskStore = signalStore(
  withState<TaskState>({ tasks: [], loading: false, error: null }),
  withComputed(({ tasks }) => ({
    completedCount: computed(() => tasks().filter(t => t.completed).length),
  })),
  withMethods((store, api = inject(TaskApiService)) => ({
    async loadTasks() {
      patchState(store, { loading: true });
      const tasks = await firstValueFrom(api.getAll());
      patchState(store, { tasks, loading: false });
    },
  })),
);
```

## Key Concepts
- **Actions**: Describe events ("what happened")
- **Reducers**: Pure functions handling state transitions
- **Selectors**: Derived/computed state (memoized)
- **Effects**: Side effects (API calls, navigation)
- **Signal Store**: Lighter-weight NgRx for simpler cases

## Success Criteria
- [ ] NgRx store with actions, reducer, selectors, effects
- [ ] Loading/error states in the store
- [ ] Components using selectors + dispatching actions
- [ ] DevTools integration (time-travel debugging)
- [ ] Signal Store comparison for simple use case
