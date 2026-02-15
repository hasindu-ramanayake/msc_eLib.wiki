# React Frontend Style Guide

This guide outlines the standards and best practices for developing the frontend of our application. The goal is to ensure code consistency, readability, and maintainability across the team.

## Table of Contents
1. [Project Structure](#1-project-structure)
2. [Naming Conventions](#2-naming-conventions)
3. [Component Best Practices](#3-component-best-practices)
4. [Hooks & State](#4-hooks--state)
5. [Styling](#5-styling)
6. [Import Order](#6-import-order)

---

## 1. Project Structure

We use a **Feature-based** folder structure where possible. Group files by what they represent in the application, rather than by file type.

### Recommended Tree
```text
src/
├── assets/          # Images, fonts, icons
├── components/      # Shared/Global UI components (Buttons, Inputs)
├── config/          # Environment variables, app configuration
├── hooks/           # Shared custom hooks
├── pages/           # Page-level components (Next.js or React Router)
├── services/        # API calls, Axios instances
├── styles/          # Global styles, variables, mixins
├── utils/           # Helper functions, formatters
├── App.jsx
└── index.jsx
```

### Component Folder Pattern
For complex components, create a folder containing the main file, styles, and tests.

```text
components/
└── Button/
    ├── Button.jsx       # The component
    ├── Button.module.css # Component-specific styles
    ├── Button.test.jsx  # Tests
    └── index.js         # Export file (optional, for cleaner imports)
```

---

## 2. Naming Conventions

| Entity | Convention | Example |
| :--- | :--- | :--- |
| **Components** | PascalCase | `UserProfile.jsx`, `SubmitButton.jsx` |
| **Files (Non-Comp)** | camelCase | `dateFormatter.js`, `apiClient.js` |
| **Folders** | PascalCase (if component) | `components/Header/` |
| **Hooks** | camelCase (prefix `use`) | `useWindowSize.js` |
| **Props** | camelCase | `<Button isLoading={true} />` |
| **Event Handlers** | `handle` + Event | `handleClick`, `handleSubmit` |
| **Prop Handlers** | `on` + Event | `onClick`, `onSubmit` |

---

## 3. Component Best Practices

### 3.1 Functional Components Only
Do not use Class components. Use Functional components with Hooks.

### 3.2 Destructure Props
Always destructure props in the function signature for readability.

**❌ Bad:**
```jsx
const UserCard = (props) => {
  return (
    <div>
      <h1>{props.name}</h1>
      <p>{props.email}</p>
    </div>
  );
};
```

**✅ Good:**
```jsx
const UserCard = ({ name, email }) => {
  return (
    <div>
      <h1>{name}</h1>
      <p>{email}</p>
    </div>
  );
};
```

### 3.3 Avoid Default Exports
Use **Named Exports**. This ensures the component name is consistent throughout the project and helps IDE auto-imports/refactoring.

**❌ Bad:**
```jsx
// Button.jsx
export default function Button() {}

// OtherFile.jsx
import Btn from './Button'; // Name mismatch is confusing
```

**✅ Good:**
```jsx
// Button.jsx
export const Button = () => {};

// OtherFile.jsx
import { Button } from './Button';
```

### 3.4 Conditional Rendering
Use Ternaries (`? :`) for else cases, and short-circuit (`&&`) only when the condition allows. **Beware of falsy zeros.**

**❌ Bad (renders '0' if items is 0):**
```jsx
{items.length && <List items={items} />}
```

**✅ Good:**
```jsx
{items.length > 0 && <List items={items} />}
// OR
{isLoading ? <Spinner /> : <Content />}
```

---

## 4. Hooks & State

### 4.1 Rules of Hooks
1. Only call hooks at the **top level**.
2. Only call hooks from **React functions**.

### 4.2 Custom Hooks
Extract complex logic into custom hooks. If a `useEffect` has more than 10 lines of logic, it probably belongs in a custom hook.

**Example:**
```jsx
// hooks/useUser.js
export const useUser = (userId) => {
  const [user, setUser] = useState(null);

  useEffect(() => {
    // fetch logic here...
  }, [userId]);

  return { user };
};
```

### 4.3 `useState` vs Derived State
Don't store state if it can be calculated from props or existing state.

**❌ Bad:**
```jsx
const [firstName, setFirstName] = useState('John');
const [lastName, setLastName] = useState('Doe');
// Redundant state
const [fullName, setFullName] = useState('John Doe'); 

const changeName = (newFirst) => {
    setFirstName(newFirst);
    setFullName(`${newFirst} ${lastName}`); // Manual sync required
}
```

**✅ Good:**
```jsx
const [firstName, setFirstName] = useState('John');
const [lastName, setLastName] = useState('Doe');

// Calculated on the fly (memoize with useMemo if expensive)
const fullName = `${firstName} ${lastName}`; 
```

---

## 6. Import Order

Keep imports organized to make files scannable. We suggest the following order:

1.  **External Libraries** (React, lodash, etc.)
2.  **Internal Paths** (Absolute imports / Aliases)
3.  **Relative Parent Imports** (`../`)
4.  **Relative Sibling Imports** (`./`)

**Example:**
```jsx
// 1. External
import { useState, useEffect } from 'react';
import axios from 'axios';

// 2. Internal / Components
import { Header } from '@/components/Header';
import { formatDate } from '@/utils/date';

// 3. Styles
import styles from './Page.module.css';
```

---

## 7. Prop Validation

Even if not using TypeScript, define expected props. Use **PropTypes** if TS is unavailable.

```jsx
import PropTypes from 'prop-types';

export const UserCard = ({ name, age }) => (
  <div>{name} is {age} years old</div>
);

UserCard.propTypes = {
  name: PropTypes.string.isRequired,
  age: PropTypes.number,
};

UserCard.defaultProps = {
  age: 18,
};
```