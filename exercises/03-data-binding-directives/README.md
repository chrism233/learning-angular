# Exercise 03: Data Binding & Directives

## Learning Objectives
- Use structural directives: `*ngIf`, `*ngFor`, `*ngSwitch`
- Use the new control flow syntax (`@if`, `@for`, `@switch`)
- Create custom attribute and structural directives

## Tasks

### Task 1: Built-in Structural Directives
```html
<!-- Classic syntax -->
<div *ngIf="isLoggedIn; else loginTemplate">
  Welcome, {{ username }}!
</div>
<ng-template #loginTemplate>
  <button (click)="login()">Log In</button>
</ng-template>

<ul>
  <li *ngFor="let item of items; let i = index; trackBy: trackById">
    {{ i + 1 }}. {{ item.name }}
  </li>
</ul>

<div [ngSwitch]="status">
  <p *ngSwitchCase="'active'">Active</p>
  <p *ngSwitchCase="'inactive'">Inactive</p>
  <p *ngSwitchDefault>Unknown</p>
</div>
```

### Task 2: New Control Flow (Angular 17+)
```html
<!-- Modern syntax — preferred for new code -->
@if (isLoggedIn) {
  <p>Welcome, {{ username }}!</p>
} @else {
  <button (click)="login()">Log In</button>
}

@for (item of items; track item.id) {
  <li>{{ item.name }}</li>
} @empty {
  <li>No items found</li>
}

@switch (status) {
  @case ('active') { <span class="badge-green">Active</span> }
  @case ('inactive') { <span class="badge-red">Inactive</span> }
  @default { <span class="badge-grey">Unknown</span> }
}
```

### Task 3: Attribute Directives
```typescript
import { Directive, ElementRef, HostListener, Input } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
  standalone: true,
})
export class HighlightDirective {
  @Input() appHighlight = 'yellow';

  constructor(private el: ElementRef) {}

  @HostListener('mouseenter') onMouseEnter() {
    this.el.nativeElement.style.backgroundColor = this.appHighlight;
  }

  @HostListener('mouseleave') onMouseLeave() {
    this.el.nativeElement.style.backgroundColor = '';
  }
}

// Usage: <p [appHighlight]="'lightblue'">Hover me</p>
```

### Task 4: Custom Structural Directive
```typescript
import { Directive, Input, TemplateRef, ViewContainerRef } from '@angular/core';

@Directive({
  selector: '[appUnless]',
  standalone: true,
})
export class UnlessDirective {
  @Input() set appUnless(condition: boolean) {
    if (!condition) {
      this.vcRef.createEmbeddedView(this.templateRef);
    } else {
      this.vcRef.clear();
    }
  }

  constructor(
    private templateRef: TemplateRef<any>,
    private vcRef: ViewContainerRef,
  ) {}
}

// Usage: <p *appUnless="isAdmin">You are not an admin</p>
```

### Task 5: Build a Filterable List
- Display a list of UK cities with population data
- Toggle between grid/list view with `@if`
- Filter by region with `ngSwitch`
- Highlight rows on hover with custom directive
- "No results" state with `@empty`

## Key Concepts
- **Structural directives** (`*ngIf`, `*ngFor`): Add/remove DOM elements
- **New control flow** (`@if`, `@for`): Cleaner syntax, better performance
- **`trackBy`/`track`**: Prevents unnecessary DOM re-creation in lists
- **Custom directives**: Reusable behavior attached to elements

## Success Criteria
- [ ] Classic (`*ngIf/*ngFor`) and modern (`@if/@for`) syntax both working
- [ ] Custom attribute directive with input
- [ ] Custom structural directive
- [ ] Filterable list with all directive types
