# Exercise 06: Reactive Forms & Validation

## Learning Objectives
- Build forms with Angular's Reactive Forms module
- Implement synchronous and async validators
- Create dynamic forms and custom form controls

## Tasks

### Task 1: Reactive Form Basics
```typescript
import { Component, inject } from '@angular/core';
import { ReactiveFormsModule, FormBuilder, Validators } from '@angular/forms';

@Component({
  standalone: true,
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="onSubmit()">
      <input formControlName="name" placeholder="Name">
      @if (form.get('name')?.errors?.['required'] && form.get('name')?.touched) {
        <span class="error">Name is required</span>
      }

      <input formControlName="email" placeholder="Email">
      @if (form.get('email')?.errors?.['email']) {
        <span class="error">Invalid email format</span>
      }

      <button [disabled]="form.invalid">Submit</button>
    </form>
  `,
})
export class UserFormComponent {
  private fb = inject(FormBuilder);

  form = this.fb.group({
    name: ['', [Validators.required, Validators.minLength(2)]],
    email: ['', [Validators.required, Validators.email]],
    age: [null, [Validators.min(18), Validators.max(120)]],
  });

  onSubmit() {
    if (this.form.valid) {
      console.log(this.form.value);
    }
  }
}
```

### Task 2: Custom Validators
```typescript
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

// Sync validator
export function noWhitespace(): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const hasWhitespace = control.value?.trim() !== control.value;
    return hasWhitespace ? { whitespace: true } : null;
  };
}

// Async validator (e.g., check username availability)
export function uniqueUsername(userService: UserService): AsyncValidatorFn {
  return (control: AbstractControl): Observable<ValidationErrors | null> => {
    return userService.checkUsername(control.value).pipe(
      map(exists => exists ? { usernameTaken: true } : null),
      catchError(() => of(null))
    );
  };
}

// Usage
this.fb.group({
  username: ['', [Validators.required, noWhitespace()], [uniqueUsername(this.userService)]],
});
```

### Task 3: Form Arrays (Dynamic Fields)
```typescript
form = this.fb.group({
  name: [''],
  skills: this.fb.array([
    this.fb.control('Angular'),
  ]),
});

get skills() {
  return this.form.get('skills') as FormArray;
}

addSkill() {
  this.skills.push(this.fb.control(''));
}

removeSkill(index: number) {
  this.skills.removeAt(index);
}
```

### Task 4: Nested Form Groups
```typescript
form = this.fb.group({
  personal: this.fb.group({
    firstName: ['', Validators.required],
    lastName: ['', Validators.required],
  }),
  address: this.fb.group({
    street: [''],
    city: [''],
    postcode: ['', [Validators.required, Validators.pattern(/^[A-Z]{1,2}\d[A-Z\d]? \d[A-Z]{2}$/i)]],
  }),
});
```

### Task 5: Build a Multi-Step Registration Form
- Step 1: Personal details (name, email, phone)
- Step 2: Address (with UK postcode validation)
- Step 3: Skills (dynamic form array)
- Step 4: Review and submit
- Progress indicator showing current step
- Validation per step before allowing next

## Key Concepts
- **Reactive Forms**: Form model defined in TypeScript, not the template
- **FormGroup**: Groups related controls
- **FormArray**: Dynamic list of controls
- **Validators**: Sync (immediate) and Async (server-side) validation
- **`formControlName`**: Links template input to form model

## Success Criteria
- [ ] Reactive form with built-in validators
- [ ] Custom sync and async validators
- [ ] Dynamic form fields with FormArray
- [ ] Nested FormGroups for complex forms
- [ ] Multi-step form with per-step validation
