---
title: "Core Building Blocks"
slug: "core-building-blocks"
topic: "redux-toolkit"
updated_at: "2026-12-25T13:28:32.006Z"
---
---
title: Redux Glossary
description: A quick-reference guide to core Redux Toolkit concepts, illustrated with a SaaS E-Commerce App.
---

# Redux Glossary

A complete reference to Redux concepts explained through a **SaaS E-Commerce App**. Once these terms click, every line of Redux code will make sense.

## 1. Core Building Blocks

### Store
The single central database in your frontend. All global app data (logged-in user, cart items, UI toggles) lives inside one big JavaScript object here.

### State
The actual data currently sitting inside the store.

```ts
// SaaS Example
{
  auth: { user: "Salek" },
  cart: { items: [shirt, shoes], total: 1200 }
}

```

### Action

A plain JavaScript object that describes *what happened* (like an event). It always has a `type` and usually a `payload` (the extra data needed).

```ts
// SaaS Example
{
  type: "cart/addItem",
  payload: { id: 1, name: "T-Shirt", price: 500 }
}

```

### Action Creator

A helper function that builds that Action object automatically so you don't have to type it by hand. With Redux Toolkit (`createSlice`), these are generated for you.

```ts
// SaaS Example
addItem({ id: 1, name: "T-Shirt", price: 500 })

```

### Reducer

A pure function that takes `(currentState, action)` and returns the new state. It is the **only** thing allowed to change the state—think of it as the rulebook for updating data.

> **SaaS Example:** *"If action is `cart/addItem`, add the product to `state.items` and update `state.total`."*

### Slice

A single feature's bundle of Redux logic (initial state + reducers + action creators) all inside one file using `createSlice()`.

* **Examples:** `authSlice.ts`, `cartSlice.ts`, `uiSlice.ts`
* Together, all of your slices make up the **Store**.

---

## 2. How Components Talk to Redux

| Concept | Hook / Component | Role | SaaS Example |
| --- | --- | --- | --- |
| **Dispatch** | `useDispatch` | The messenger function called inside a React/Next.js component to send an Action to the Store. | User clicks **Add to Cart** → `dispatch(addItem(product))` |
| **Selector** | `useSelector` | The reader function used to grab a specific piece of data from the Store. Automatically re-renders the component when that data changes. | `const cartItems = useSelector((state) => state.cart.items)` |
| **Provider** | `<Provider store={store}>` | A wrapper component (usually in a Client Component wrapper in Next.js) that gives every component inside it access to the Redux Store. | Wrap root layout/app in `<Provider store={store}>` |

---

## 3. Advanced & Async Terms

### Middleware

A checkpoint/plugin that sits between `dispatch(action)` and the reducer. Before an action updates the state, middleware can inspect it, log it, stop it, or handle async API calls.

### Thunk (`redux-thunk` / `createAsyncThunk`)

Normally, `dispatch()` only accepts plain objects (`{ type, payload }`). A thunk lets you dispatch a **function** instead—which is how you run async code like calling your FastAPI backend (`fetch('/api/orders')`), waiting for the response, and then dispatching the result (`pending`, `fulfilled`, `rejected`).

### RTK Query (`createApi`)

Redux Toolkit's built-in data fetching and caching tool (similar to TanStack Query). Instead of manually writing thunks, loading states, and error states for every FastAPI endpoint, RTK Query auto-generates hooks like `useGetProductsQuery()` and handles caching for you.

### Immer

A library built into Redux Toolkit under the hood. Normally in Redux you must never mutate state directly (`state.items.push(...)` is forbidden). Immer lets you write clean mutating code like `state.items.push(item)`, and it safely converts it into an immutable copy behind the scenes.

---
