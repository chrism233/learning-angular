# Exercise 08: RxJS & Reactive Patterns

## Learning Objectives
- Master core RxJS operators used in Angular
- Handle async data streams reactively
- Implement common patterns: debounce, switchMap, combineLatest

## Tasks

### Task 1: Essential Operators
```typescript
import { of, from, interval, timer, Subject, BehaviorSubject } from 'rxjs';
import { map, filter, tap, take, switchMap, mergeMap, catchError, debounceTime, distinctUntilChanged, combineLatestWith, startWith } from 'rxjs/operators';

// map — transform values
of(1, 2, 3).pipe(map(x => x * 10)).subscribe(console.log); // 10, 20, 30

// filter — keep matching values
of(1, 2, 3, 4, 5).pipe(filter(x => x % 2 === 0)).subscribe(console.log); // 2, 4

// switchMap — flatten + cancel previous (most common in Angular)
searchInput$.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(term => this.http.get(`/api/search?q=${term}`))
).subscribe(results => this.results = results);
```

### Task 2: Type-Ahead Search
```typescript
@Component({
  template: `
    <input #search (input)="search$.next(searchInput.value)">
    @for (result of results$ | async; track result.id) {
      <div>{{ result.name }}</div>
    }
  `,
})
export class SearchComponent {
  search$ = new Subject<string>();
  
  results$ = this.search$.pipe(
    debounceTime(300),           // Wait 300ms after last keystroke
    distinctUntilChanged(),       // Only if value changed
    filter(term => term.length >= 2), // Min 2 chars
    switchMap(term =>             // Cancel previous request
      this.api.search(term).pipe(
        catchError(() => of([]))  // Handle errors gracefully
      )
    ),
  );
}
```

### Task 3: Combining Streams
```typescript
// combineLatest — react when ANY source changes
@Component({ /* ... */ })
export class FilteredListComponent {
  private api = inject(ApiService);
  
  category$ = new BehaviorSubject<string>('all');
  sortBy$ = new BehaviorSubject<string>('name');
  
  items$ = combineLatest([this.category$, this.sortBy$]).pipe(
    switchMap(([category, sortBy]) => 
      this.api.getItems({ category, sortBy })
    ),
  );
}

// forkJoin — wait for ALL to complete (like Promise.all)
import { forkJoin } from 'rxjs';

forkJoin({
  users: this.api.getUsers(),
  tasks: this.api.getTasks(),
  settings: this.api.getSettings(),
}).subscribe(({ users, tasks, settings }) => {
  // All three loaded
});
```

### Task 4: Subjects
```typescript
// Subject — multicast, no initial value
const clicks$ = new Subject<MouseEvent>();

// BehaviorSubject — has current value, emits to new subscribers
const currentUser$ = new BehaviorSubject<User | null>(null);
console.log(currentUser$.getValue()); // null

// ReplaySubject — replays N last values to new subscribers
const notifications$ = new ReplaySubject<Notification>(5);

// AsyncSubject — emits only the last value, only when complete
const result$ = new AsyncSubject<Result>();
```

### Task 5: Build a Real-Time Dashboard
- Search bar with type-ahead (debounce + switchMap)
- Category filter + sort (combineLatest)
- Auto-refresh every 30 seconds (interval + switchMap)
- Cancel previous requests on new input
- Error recovery with retry

## Key Concepts
- **switchMap**: Flattens + cancels previous (HTTP requests)
- **mergeMap**: Flattens + keeps all (parallel operations)
- **debounceTime**: Wait for pause in emissions (search input)
- **distinctUntilChanged**: Skip duplicate consecutive values
- **BehaviorSubject**: Observable + current value (like state)
- **`| async` pipe**: Subscribe/unsubscribe automatically in templates

## Success Criteria
- [ ] Type-ahead search with debounce + switchMap
- [ ] Combined filters with combineLatest
- [ ] Parallel data loading with forkJoin
- [ ] Subject types understood and used appropriately
- [ ] All subscriptions properly cleaned up (async pipe or takeUntilDestroyed)
