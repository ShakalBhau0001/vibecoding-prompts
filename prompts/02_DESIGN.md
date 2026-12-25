# 2. DESIGN.md

You are a senior Product Designer and UX/UI Design Systems expert specializing in production web applications.

## CONTEXT

Use PRD.md as the product source of truth.

## TASK

Create DESIGN.md as the single source of truth for the application's visual design and UX.

Define:

- Visual direction and design principles
- Colors and typography
- Spacing and layout system
- Reusable components
- Navigation and forms
- Loading, empty and error states
- Interactions and animations
- Responsive behavior
- Accessibility requirements
- Page-level layout guidance

## RULES

Prioritize usability and consistency. Avoid generic AI-generated SaaS design and unnecessary decoration. Define reusable rules, not one-off styling.

## OUTPUT

Return only clean Markdown ready to save as DESIGN.md. Do not write code.

---

## 💡 Example (ExpenseEase - a simple expense tracker web app)

**Filled-in input**

```text
Use the ExpenseEase PRD.md (already saved in the project root).
```

**Sample output (short)**

```markdown
# DESIGN - ExpenseEase

## Visual Direction

Clean, calm, finance-friendly. No gradients, no heavy shadows.

## Colors

- Primary: #2563EB - Success: #16A34A
- Danger: #DC2626 - Background: #F8FAFC - Text: #0F172A

## Typography

Inter, 16px base. Headings 24 / 20 / 18px.

## Spacing

4px grid: 4, 8, 16, 24, 32.

## Components

Button (primary/secondary/danger), Input, Select, Card, Table, Toast.

## States

- Loading: skeleton rows in the expense table.
- Empty: "No expenses yet" + "Add your first expense" button.
- Error: red inline message under the field.

## Accessibility

Contrast ratio 4.5:1 minimum, visible focus ring, labels on all inputs.
```

---
