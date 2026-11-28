# Aura Commerce — Multi-Wishlist & Merge Engine
> **Author:** Akhilesh Kushwah  
> **Target:** Swym CX AI-Proficiency Build Round  
> **Role:** Technical Support Engineer Assessment  

---

## 📌 Executive Overview
This project is a high-performance, responsive e-commerce storefront engineered with a multi-list wishlist system and a conflict-free **Wishlist Merging Engine**. 

Designed specifically around the merchant and customer challenges addressed by **Swym Wishlist Plus**, it handles the real-world complexities of identity transitions (Guest to Logged-in), multiple thematic wishlists, and item deduplication.

---

## 🚀 Key Features

### 1. Multi-Wishlist Architecture
* Customers can create, manage, and toggle between multiple personalized wishlists (e.g., *"My Favorites"*, *"Holiday Gift Ideas"*, *"Work Essentials"*).
* Real-time heart toggles across catalog cards with synchronous badge count updates.

### 2. The Core Wishlist Merge Engine
* **Source & Target Selector:** Seamlessly merge any two distinct lists into one.
* **Intelligent Deduplication:** When a product exists in both lists, the engine prevents duplicated UI cards, combines customer notes (`"Note A | Note B"`), and preserves the earliest `addedAt` timestamp to maintain customer purchase intent history.
* **Post-Merge Flexibility:** Supports archiving/deleting the source list or retaining an empty shell.
* **Safety Guards:** Guard clauses prevent invalid self-merges or attempts to merge empty lists.

### 3. Swym Real-World Scenario: Guest &rarr; Account Sync
* An integrated **"Simulate Guest &rarr; Account Merge"** banner replicates the exact scenario where an anonymous visitor browses, creates a wishlist on mobile/incognito, and later authenticates into their permanent account.

### 4. Automated Verification Console (For Evaluators)
* A built-in floating **Test Runner** (`🧪`) allows evaluators to run automated unit test assertions verifying deduplication, timestamp preservation, and guard clauses directly in the browser console/UI.

### 5. Robust Persistence
* Backed by `localStorage` state serialization to ensure lists survive page refreshes, tab closures, and network drops.

---

## 🛠️ Data Schemas

### Product Object
```json
{
  "id": "prod_01",
  "title": "Minimalist Canvas Backpack",
  "price": 64.99,
  "category": "Accessories",
  "image": "https://images.unsplash.com/photo-1553062407-98eeb64c6a62?auto=format&fit=crop&w=600&q=80",
  "description": "Durable water-resistant canvas daily backpack with 15-inch laptop sleeve."
}
```

### Wishlist Container & Item
```json
{
  "id": "wl_favorites",
  "name": "My Favorites",
  "isDefault": true,
  "createdAt": 1732680000000,
  "items": [
    {
      "productId": "prod_01",
      "addedAt": 1732684800000,
      "note": "For everyday office commute"
    }
  ]
}
```

---

## 🧪 How to Test the Merge Engine
1. **Open the live application**.
2. Notice that the catalog already has products pre-populated in two sample lists: *"My Favorites"* and *"Holiday Gift Ideas"*.
   *(Note: Product `prod_02` - Classic Oxford Cotton Shirt is intentionally placed in both lists to demonstrate deduplication).*
3. Click the top header button: **`⇄ Merge Lists`**.
4. Select **Source:** *"Holiday Gift Ideas"* and **Target:** *"My Favorites"*.
5. Observe the live preview analysis detecting the duplicate and calculating the exact net item count.
6. Click **Execute Merge Engine**.
7. Open **`❤️ Wishlists`** to verify:
   * The duplicate shirt appears exactly **once**.
   * Notes from both lists have been merged cleanly.
   * Total badge counts reflect the accurate unified set.
8. Click **`🧪 Verification Test Runner`** at the bottom-right to execute the automated assertion test suite.

---

## 💻 Tech Stack
* **Frontend:** Vanilla HTML5, Modern CSS (Flexbox, CSS Grid, Custom Properties, Glassmorphism).
* **Scripting:** Pure Vanilla ES6+ JavaScript (Object-Oriented Event-Driven Engine).
* **Hosting:** GitHub Pages (Instant CDN deployment).
