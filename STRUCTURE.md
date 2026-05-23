# Final Folder Tree

```bash
src/
├── features/
│   ├── auth/
│   │   ├── LoginForm.jsx
│   │   ├── LogoutButton.jsx
│   │   ├── loginService.js
│   │   └── useLogin.js
│   │
│   ├── cart/
│   │   ├── CartItem.jsx
│   │   ├── CartSummary.jsx
│   │   ├── CheckoutModal.jsx
│   │   ├── cartService.js
│   │   └── useCart.js
│   │
│   ├── products/
│   │   ├── ProductCard.jsx
│   │   ├── ProductList.jsx
│   │   ├── productsService.js
│   │   └── useProducts.js
│   │
│   ├── orders/
│   │   ├── OrderCard.jsx
│   │   ├── OrdersList.jsx
│   │   └── ordersService.js
│   │
│   └── dashboard/
│       └── Dashboard.jsx
│
├── components/
│   ├── Button.jsx
│   ├── Modal.jsx
│   ├── Spinner.jsx
│   ├── EmptyState.jsx
│   ├── ErrorMessage.jsx
│   └── Navbar.jsx
│
├── hooks/
│   └── useDebounce.js
│
├── utils/
│   ├── formatCurrency.js
│   └── truncateText.js
│
├── services/
│   └── apiClient.js
│
├── App.jsx
├── main.jsx
└── index.css
```

---

# Folder Rules

## `features/`

The `features/` folder contains code that belongs to one specific product feature only. Each feature owns its own components, hooks, and service files so related logic stays together and is easy to find. Examples include `features/auth/LoginForm.jsx`, `features/cart/cartService.js`, and `features/orders/OrdersList.jsx`. The rule is simple: **if a file is only used by one feature, it belongs inside that feature’s folder.**

---

## `components/`

The `components/` folder contains reusable UI components shared across multiple features. These components are not tied to any single business feature and can be imported anywhere in the app. Examples include `Button.jsx`, `Modal.jsx`, `Spinner.jsx`, and `Navbar.jsx`. The placement test is: **if two or more features use the component, it belongs in `components/`.**

---

## `hooks/`

The `hooks/` folder stores reusable custom React hooks that are not specific to a single feature. These hooks help manage shared logic across the application. An example is `useDebounce.js`. The rule is: **if the hook can be used by multiple features and contains no feature-specific business logic, it belongs in `hooks/`.**

---

## `utils/`

The `utils/` folder contains pure helper functions with no React dependencies and no side effects. These functions simply take input and return output. Examples include `formatCurrency.js` and `truncateText.js`. The rule is: **if the file is a pure utility function and can be tested independently, it belongs in `utils/`.**

---

## `services/`

The `services/` folder contains shared external service configuration such as API setup or HTTP clients. In this project, `apiClient.js` belongs here because it provides the base API connection used by multiple features. The rule is: **if the file handles shared external communication or configuration, it belongs in `services/`. Feature-specific service files stay inside their respective feature folders.**

---

# Decision Tree

When adding a new file, use this decision tree:

### 1. Is the file used by only one feature?

**Yes →** Place it in `src/features/[feature-name]/`

**No →** Continue to Question 2

---

### 2. Is it a reusable UI component that renders JSX?

**Yes →** Place it in `src/components/`

**No →** Continue to Question 3

---

### 3. Is it a reusable custom React hook?

**Yes →** Place it in `src/hooks/`

**No →** Continue to Question 4

---

### 4. Is it a pure helper function with no side effects?

**Yes →** Place it in `src/utils/`

**No →** Place it in `src/services/`

---

# Adding a New Feature

To add a new feature to this project, follow these steps:

### Step 1

Create a new feature folder inside `src/features/`.

Example:

```bash
mkdir src/features/payments
```

---

### Step 2

Add all feature-specific files inside that folder.

Example:

```bash
PaymentForm.jsx
paymentService.js
usePayment.js
```

---

### Step 3

If any component becomes reusable across multiple features, move it to `src/components/`.

---

### Step 4

If any hook becomes reusable across multiple features, move it to `src/hooks/`.

---

### Step 5

If any helper function becomes shared and pure, move it to `src/utils/`.

---

### Step 6

Update import paths and document the new feature in `STRUCTURE.md`.

---

# Before vs After

## Before

The project used a flat folder structure where every file was placed directly inside `src/`. Components, hooks, utilities, and services were mixed together, making navigation confusing and slowing down development. Finding something specific like the cart checkout logic required searching through many unrelated files.

---

## After

The project now uses a feature-based architecture where each feature owns its own code, and shared resources are clearly separated into dedicated folders. For example, the cart checkout logic can now be found immediately in `src/features/cart/CheckoutModal.jsx`. This structure improves onboarding, debugging, scalability, and overall maintainability.