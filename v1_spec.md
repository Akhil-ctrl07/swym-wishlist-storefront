# v1 Spec Doc: E-commerce Storefront with Wishlist Merging Engine
**Author:** Akhilesh Kushwah  
**Role:** Technical Support Engineer Candidate (CX AI-Proficiency Build)  
**Target:** Swym Technical Assessment  
**Date:** November 2026  

---

## 1. Problem Statement & Context
Swym powers merchant-facing wishlist and engagement apps for e-commerce. A persistent challenge in e-commerce wishlists is managing user identity and list state across sessions (e.g., Anonymous Guest vs. Authenticated User, or specialized thematic lists like "Birthday Wishlist" vs. "Favorites").

The core objective of this build is to create a responsive, clean e-commerce storefront with a multi-list wishlist system that supports a robust, conflict-free **Wishlist Merging Engine**.

---

## 2. Core Entities & Data Schema

### 2.1 Product Schema
```json
{
  "id": "prod_01",
  "title": "Minimalist Canvas Backpack",
  "price": 64.99,
  "category": "Accessories",
  "image": "https://images.unsplash.com/photo-1553062407-98eeb64c6a62?auto=format&fit=crop&w=600&q=80",
  "inStock": true,
  "description": "Durable water-resistant canvas daily backpack with 15-inch laptop sleeve."
}
```

### 2.2 Wishlist Item Schema
```json
{
  "productId": "prod_01",
  "addedAt": 1732684800000,
  "note": "Gift idea for cousin"
}
```

### 2.3 Wishlist Container Schema
```json
{
  "id": "wl_default",
  "name": "My Favorites",
  "createdAt": 1732680000000,
  "isDefault": true,
  "items": []
}
```

---

## 3. The Wishlist Merge Engine Architecture

### 3.1 The User Flow
1. User can create multiple custom wishlists (e.g., "Default Wishlist", "Holiday Shopping", "Work Essentials").
2. Products can be added to any specific wishlist via a clean heart/bookmark toggle.
3. User opens the **Wishlist Manager / Merge Modal**.
4. User selects a **Source List (List A)** and a **Target List (List B)**.
5. User initiates the **Merge**.

### 3.2 Merge Strategy & Conflict Resolution Logic
When merging `List A` (Source) into `List B` (Target):
* **Union of Sets:** All items in `List A` are combined into `List B`.
* **Deduplication Rule (Edge Case 1):** If `productId` exists in both lists:
  * Do NOT create duplicate product entries in the UI.
  * Retain the existing item in `List B`, but keep the earlier `addedAt` timestamp to preserve the customer's intent history.
  * If a custom note exists on either, concatenate or prioritize the non-empty note.
* **Source List Post-Merge Behavior (Edge Case 2):**
  * Provide the user with a choice: "Keep Source List" or "Archive/Delete Source List after merge".
  * Default safe behavior: Retain Source List marked as merged or delete after explicit confirmation.
* **Empty List Handling (Edge Case 3):**
  * Prevent merge execution if either list has 0 items, surfacing an empathetic alert.
* **Identity Merging Simulation (Guest to Logged-in):**
  * Support a 1-click "Simulate Guest Merge" to demonstrate Swym's real-world scenario (migrating guest session items into the authenticated user's wishlist).

---

## 4. Technical Stack & Architecture
* **Frontend:** Vanilla HTML5, modern CSS (Flexbox/Grid, e-commerce card UI, modal drawers), Vanilla JavaScript (ES6+ Modules/Classes).
* **State Management:** Reactive state pattern with pub/sub or event-driven re-renders.
* **Persistence:** `localStorage` with JSON serialization to survive page reloads and browser crashes.
* **Deployment:** GitHub Pages (static, fast CDN, zero config).

---

## 5. Test Matrix & Verification Checklist
- [ ] Add item to Wishlist A. Verify heart icon status and counter badge.
- [ ] Create Wishlist B and add different items.
- [ ] Add the same item to both Wishlist A and Wishlist B.
- [ ] Execute Merge: Verify duplicate item appears exactly once in the combined target list.
- [ ] Verify `localStorage` persistence across hard refresh (F5).
- [ ] Mobile responsive layout testing (375px to 1440px).
