# Exercise 13: Component Libraries & Design Systems

## Learning Objectives
- Use Angular Material and Angular CDK
- Build a reusable component library
- Implement theming and accessibility

## Tasks

### Task 1: Angular Material Setup
```bash
ng add @angular/material
```

```typescript
// Use Material components
import { MatButtonModule } from '@angular/material/button';
import { MatInputModule } from '@angular/material/input';
import { MatTableModule } from '@angular/material/table';
import { MatDialogModule } from '@angular/material/dialog';

@Component({
  standalone: true,
  imports: [MatButtonModule, MatInputModule, MatTableModule],
  template: `
    <mat-form-field>
      <mat-label>Search</mat-label>
      <input matInput [(ngModel)]="searchTerm">
    </mat-form-field>

    <table mat-table [dataSource]="dataSource">
      <ng-container matColumnDef="name">
        <th mat-header-cell *matHeaderCellDef>Name</th>
        <td mat-cell *matCellDef="let row">{{ row.name }}</td>
      </ng-container>
      <tr mat-header-row *matHeaderRowDef="displayedColumns"></tr>
      <tr mat-row *matRowDef="let row; columns: displayedColumns"></tr>
    </table>

    <button mat-raised-button color="primary" (click)="onCreate()">
      Create New
    </button>
  `,
})
export class DataTableComponent { }
```

### Task 2: Angular CDK (Component Dev Kit)
```typescript
// Drag and drop
import { DragDropModule, CdkDragDrop, moveItemInArray } from '@angular/cdk/drag-drop';

@Component({
  imports: [DragDropModule],
  template: `
    <div cdkDropList (cdkDropListDropped)="drop($event)">
      @for (item of items; track item.id) {
        <div cdkDrag class="draggable">{{ item.name }}</div>
      }
    </div>
  `,
})
export class KanbanColumnComponent {
  drop(event: CdkDragDrop<string[]>) {
    moveItemInArray(this.items, event.previousIndex, event.currentIndex);
  }
}

// Overlay (Custom dropdowns, tooltips)
import { Overlay, OverlayRef } from '@angular/cdk/overlay';
```

### Task 3: Custom Component Library
```typescript
// Reusable button component
@Component({
  selector: 'ui-button',
  standalone: true,
  template: `
    <button 
      [class]="'btn btn-' + variant()" 
      [disabled]="disabled()"
      [attr.aria-label]="ariaLabel()">
      <ng-content />
    </button>
  `,
  styles: [`
    .btn { padding: 8px 16px; border-radius: 4px; cursor: pointer; }
    .btn-primary { background: var(--primary); color: white; }
    .btn-secondary { background: var(--secondary); color: white; }
    .btn-danger { background: var(--danger); color: white; }
  `],
})
export class ButtonComponent {
  variant = input<'primary' | 'secondary' | 'danger'>('primary');
  disabled = input(false);
  ariaLabel = input<string>();
}

// Usage: <ui-button variant="primary">Save</ui-button>
```

### Task 4: Theming
```scss
// Custom Material theme
@use '@angular/material' as mat;

$primary: mat.define-palette(mat.$indigo-palette);
$accent: mat.define-palette(mat.$pink-palette);

$light-theme: mat.define-light-theme((
  color: (primary: $primary, accent: $accent),
  typography: mat.define-typography-config(),
));

$dark-theme: mat.define-dark-theme((
  color: (primary: $primary, accent: $accent),
));

@include mat.all-component-themes($light-theme);

.dark-theme {
  @include mat.all-component-colors($dark-theme);
}
```

### Task 5: Build a Design System
- 5+ reusable components (Button, Card, Modal, Input, Badge)
- Light/dark theme toggle
- Accessibility: ARIA labels, keyboard navigation
- Storybook for component documentation
- Published as an Angular library

```bash
# Generate library
ng generate library my-ui-lib

# Build library
ng build my-ui-lib

# Use in app
import { ButtonComponent } from 'my-ui-lib';
```

## Key Concepts
- **Angular Material**: Google's Material Design components for Angular
- **CDK**: Low-level primitives (drag-drop, overlay, virtual scroll, a11y)
- **Angular Library**: Reusable package publishable to npm
- **Theming**: CSS custom properties + Material theming system

## Success Criteria
- [ ] Angular Material components integrated
- [ ] CDK drag-and-drop working
- [ ] 5+ custom reusable components
- [ ] Light/dark theme toggle
- [ ] Angular library generated and built
