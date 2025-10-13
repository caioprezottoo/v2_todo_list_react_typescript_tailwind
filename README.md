# TodoList

A modern, minimalist task management application built with React, TypeScript, and Tailwind CSS.

## Features

- ✅ Create, edit, and delete tasks
- ✅ Mark tasks as complete/incomplete
- ✅ Persistent storage using localStorage
- ✅ Responsive design for mobile and desktop
- ✅ Loading states and skeleton components
- ✅ Component library showcase page

## Tech Stack

- **React**
- **TypeScript**
- **Vite**
- **React Router**
- **Tailwind CSS**
- **Class Variance Authority (CVA)**
- **use-local-storage**


## Project Structure

```
src/
├── assets/
│   ├── icons/          # SVG icons
│   └── images/         # Logo and images
├── components/         # Reusable UI components
│   ├── Badge.tsx
│   ├── Button.tsx
│   ├── ButtonIcon.tsx
│   ├── Card.tsx
│   ├── Container.tsx
│   ├── Icon.tsx
│   ├── InputCheckbox.tsx
│   ├── InputText.tsx
│   ├── Skeleton.tsx
│   └── Text.tsx
├── core-components/    # Application-specific components
│   ├── Footer.tsx
│   ├── Header.tsx
│   ├── MainContent.tsx
│   ├── TaskItem.tsx
│   ├── TasksList.tsx
│   └── TasksSummary.tsx
├── hooks/             # Custom React hooks
│   ├── UseTask.ts
│   └── UseTasks.ts
├── models/            # TypeScript interfaces and types
│   └── Task.ts
├── pages/             # Page components
│   ├── LayoutMain.tsx
│   ├── PageComponents.tsx
│   └── PageHome.tsx
├── variants/          # CVA variant definitions
│   ├── badge-variants.ts
│   ├── button-variants.ts
│   ├── button-icon-variants.ts
│   ├── card-variants.ts
│   ├── container-variants.ts
│   ├── icon-variants.ts
│   ├── input-checkbox-variants.ts
│   ├── input-text-variants.ts
│   ├── skeleton-variants.ts
│   └── text-variants.ts
├── App.tsx
├── main.tsx
└── index.css
```

## Component Library

The project includes a comprehensive set of reusable components:

- **Badge** - Display counters and status indicators
- **Button** - Primary action buttons with icon support
- **ButtonIcon** - Icon-only buttons for compact UIs
- **Card** - Container component with shadow and border
- **Container** - Responsive page container
- **Icon** - SVG icon wrapper with animation support
- **InputCheckbox** - Custom styled checkbox
- **InputText** - Text input with focus states
- **Skeleton** - Loading state placeholders
- **Text** - Typography component with variants

## Design System

### Colors

- **Gray**: `100`, `200`, `300`, `400`
- **Green**: `light`, `base`, `dark`
- **Pink**: `light`, `base`, `dark`
- **White**

### Typography

- `body-sm-bold` - 14px, semibold
- `body-md` - 16px, normal
- `body-md-bold` - 16px, semibold

## Usage

### Creating a Task

1. Click the "Nova Tarefa" button
2. Enter your task title
3. Press Enter or click the check icon to save

### Editing a Task

1. Click the pencil icon on any task
2. Modify the task title
3. Press Enter or click the check icon to save

### Completing a Task

Click the checkbox next to any task to mark it as complete/incomplete.

### Deleting a Task

Click the trash icon on any task to delete it permanently.
