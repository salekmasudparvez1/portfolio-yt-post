---
title: "Introduction"
slug: "introduction"
topic: "redux-toolkit"
updated_at: "2026-12-25T11:02:07.085Z"
---
# **What is Redux Toolkit and why use it in Next.js?**

Think of a Next.js application like an online shopping website.

Imagine you have:

- Navbar
- Product listing
- Shopping cart
- Checkout page
- User profile

All these components may need access to the same data.

**This is where Redux Toolkit becomes useful.**

## **1. What is Redux Toolkit?**

Redux Toolkit (RTK) is a state management library that helps you manage and share application data across multiple components.

Think of it as a **central storage room for your frontend application.**
![Redux toolkit](https://raw.githubusercontent.com/salekmasudparvez1/portfolio-yt-post/main/redux-toolkit/assets/image-my2vd6xg.png)

## **2. Why use it in Next.js?**

Without Redux:

Imagine adding a product to your cart. You need to share cart data between the Navbar, Product page and Checkout page.

Passing data through multiple component levels can become complicated. This is called **Prop Drilling**.

With Redux:

- One central store manages shared state.
- Any connected component can access that state.
- Components can update state by dispatching actions.
- You can maintain predictable state updates.

## **3. Real-world example**


## **4. What can you manage with Redux?**

| Feature           | Example                    |
| ----------------- | -------------------------- |
| Authentication UI | User information           |
| Shopping cart     | Cart products and quantity |
| Wishlist          | Saved products             |
| Theme             | Dark / Light mode          |
| Notifications     | Unread notification count  |
| Multi-step forms  | Shared form progress       |

Important: Redux does not replace your backend database or authentication system.

## **5. Do you always need Redux in Next.js?**

**No!** Next.js already provides several state-management options.

| Requirement                           | Recommended approach                   |
| ------------------------------------- | -------------------------------------- |
| Local component state                 | `useState`                             |
| Share state in a small component tree | React Context                          |
| Complex global client state           | Redux Toolkit                          |
| Server data fetching and caching      | RTK Query or other data-fetching tools |
| Server-side data                      | Next.js Server Components and backend  |

## **Remember this**

- **Next.js:** Builds your application.
- **React:** Builds your UI.
- **Redux Toolkit:** Manages shared client-side state.
- **Backend/API:** Handles business logic and persistent data.
- **Database:** Stores persistent information.

**My recommendation:** Learn Redux Toolkit with a Next.js e-commerce project. It will help you understand practical state management much faster.
