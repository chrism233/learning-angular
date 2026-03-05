# Exercise 12: Testing

## Learning Objectives
- Unit test components, services, and pipes
- Test with both Jasmine/Karma and Jest
- Write integration tests with Angular Testing Library

## Tasks

### Task 1: Component Testing
```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { TaskListComponent } from './task-list.component';
import { TaskService } from '../services/task.service';

describe('TaskListComponent', () => {
  let component: TaskListComponent;
  let fixture: ComponentFixture<TaskListComponent>;
  let mockTaskService: jasmine.SpyObj<TaskService>;

  beforeEach(async () => {
    mockTaskService = jasmine.createSpyObj('TaskService', ['getAll', 'delete']);
    mockTaskService.getAll.and.returnValue(of([
      { id: 1, title: 'Test Task', completed: false },
    ]));

    await TestBed.configureTestingModule({
      imports: [TaskListComponent],
      providers: [{ provide: TaskService, useValue: mockTaskService }],
    }).compileComponents();

    fixture = TestBed.createComponent(TaskListComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should render tasks', () => {
    const taskElements = fixture.nativeElement.querySelectorAll('.task-card');
    expect(taskElements.length).toBe(1);
    expect(taskElements[0].textContent).toContain('Test Task');
  });

  it('should call delete on service', () => {
    mockTaskService.delete.and.returnValue(of(void 0));
    component.onDelete(1);
    expect(mockTaskService.delete).toHaveBeenCalledWith(1);
  });
});
```

### Task 2: Service Testing
```typescript
import { TestBed } from '@angular/core/testing';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { provideHttpClient } from '@angular/common/http';
import { TaskApiService } from './task-api.service';

describe('TaskApiService', () => {
  let service: TaskApiService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideHttpClient(),
        provideHttpClientTesting(),
      ],
    });
    service = TestBed.inject(TaskApiService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => httpMock.verify());

  it('should fetch tasks', () => {
    const mockTasks = [{ id: 1, title: 'Test', completed: false }];

    service.getAll().subscribe(tasks => {
      expect(tasks.length).toBe(1);
      expect(tasks[0].title).toBe('Test');
    });

    const req = httpMock.expectOne('/api/tasks');
    expect(req.request.method).toBe('GET');
    req.flush(mockTasks);
  });
});
```

### Task 3: Pipe Testing
```typescript
import { TimeAgoPipe } from './time-ago.pipe';

describe('TimeAgoPipe', () => {
  const pipe = new TimeAgoPipe();

  it('should return "just now" for recent dates', () => {
    const now = new Date();
    expect(pipe.transform(now)).toBe('just now');
  });

  it('should return minutes ago', () => {
    const fiveMinAgo = new Date(Date.now() - 5 * 60 * 1000);
    expect(pipe.transform(fiveMinAgo)).toBe('5m ago');
  });
});
```

### Task 4: Angular Testing Library
```typescript
import { render, screen, fireEvent } from '@testing-library/angular';
import { TaskFormComponent } from './task-form.component';

describe('TaskFormComponent', () => {
  it('should submit form with valid data', async () => {
    const onSubmit = jest.fn();
    
    await render(TaskFormComponent, {
      componentProperties: { submitted: onSubmit },
    });

    const nameInput = screen.getByLabelText('Task name');
    await fireEvent.input(nameInput, { target: { value: 'New Task' } });

    const submitBtn = screen.getByRole('button', { name: /submit/i });
    await fireEvent.click(submitBtn);

    expect(onSubmit).toHaveBeenCalledWith(expect.objectContaining({
      name: 'New Task',
    }));
  });

  it('should show validation error', async () => {
    await render(TaskFormComponent);

    const submitBtn = screen.getByRole('button', { name: /submit/i });
    await fireEvent.click(submitBtn);

    expect(screen.getByText('Name is required')).toBeInTheDocument();
  });
});
```

### Task 5: Full Test Suite
- Unit tests for all services (mock HTTP)
- Component tests for all pages
- Pipe tests
- Guard tests
- Interceptor tests
- Target: 80%+ code coverage

```bash
# Run tests
ng test

# Run with coverage
ng test --code-coverage

# Run specific test file
ng test --include='**/task*.spec.ts'
```

## Key Concepts
- **TestBed**: Angular's test module configuration
- **ComponentFixture**: Wrapper for component + DOM testing
- **HttpTestingController**: Mock HTTP requests/responses
- **jasmine.createSpyObj**: Create mock services
- **Angular Testing Library**: User-centric testing (queries by role, label)

## Success Criteria
- [ ] Component tests with mocked services
- [ ] Service tests with HttpTestingController
- [ ] Pipe tests (pure functions, easy to test)
- [ ] Angular Testing Library for form testing
- [ ] 80%+ code coverage across the app
