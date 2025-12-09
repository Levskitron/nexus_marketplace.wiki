# 📌 Nexus Marketplace — Project Progress & Status Tracker  
_Updated: 09/12/2025_

This page provides an up-to-date file-level status overview of all components in the **Nexus Marketplace** project.

---

# 🔑 Status Key

| Icon | Meaning |
|------|---------|
| ✅ | Complete — fully implemented & functional |
| 🚧 | In Progress — partially implemented or needs refinement |
| ⏳ | Pending — exists but not yet developed |
| ❌ | Removed — no longer part of the project |

---

# ⚙️ Backend Status Overview  
Backend logic, routing, authentication, marketplace features, and database integration are primarily developed by **Levi Mair**.

---

## 📁 Root Directory Files

| File | Purpose | Status | Notes |
|------|---------|--------|-------|
| **app.py** | App entry, blueprint registration | ✅ | Fully operational |
| **config.py** | Configuration settings | ⏳ | Haven't started |
| **database.py** | SQLAlchemy initialization | ✅ | Solid and stable |
| **forms.py** | WTForms declarations | 🚧 | ProductForm + ReviewForm done; CheckoutForm unused |
| **models.py** | SQLAlchemy ORM models | 🚧 | Fully functional; some tables (tickets, credits, admin_logs) not yet wired |
| **seed_categories.py** | Seeds DB categories | ✅ | Required by dynamic category system, works fine |

---

## 📦 Blueprints (Backend Routing)

| Blueprint | Status | Notes |
|-----------|--------|-------|
| **auth** | 🚧 | Login/register working; may require polish |
| **home** | 🚧 | Almost all static/info pages completed (home, about, etc.) |
| **shop** | 🚧 | Product pages, reviews, search, & category system fully implemented; shop root unused |
| **account** | 🚧 | Cart, checkout, orders, and account settings working; credits system not yet implemented |
| **seller** | 🚧 | Dashboard, order management, product CRUD all working |

---

# 🖥️ Frontend Templates Status  
HTML skeletons were created by **Levi Mair**, visual styling is being completed by the Front-End team.

---

## 📄 Core Shared Templates

| File | Status | Notes |
|------|--------|-------|
| **components/navbar.html** | 🚧 | Mostly complete; adjusted for new category system |
| **base.html** | ❌ | Removed, each page will have its own HTML |
| **footer.html** | ❌ | Not implemented |

---

## 👤 Authentication (Aidan Gibb)

| Template | Status | Notes |
|----------|--------|-------|
| **auth/register.html** | 🚧 | Functional but needs more styling (Azam wants more) |

---

## 🧍 Account Pages (Aidan Gibb & Tristan Duffy)

| Template | Status | Notes |
|----------|--------|-------|
| **account/my_account.html** | 🚧 | Core features done; profile images not implemented; credits not displayed |
| **account/cart.html** | 🚧 | Working cart layout |
| **account/checkout.html** | 🚧 | Functional checkout; currently uses plain form (no CheckoutForm) |
| **account/order_history.html** | 🚧 | Almost fully implemented, needs styled |
| **account/order_confirmation.html** | 🚧 | Almost complete, needs styled |
| **account/support.html** | 🚧 | Contact form layout done; ticket system not yet implemented |

---

## 🏠 Home & Static Pages (Imdad Chaklader & Nathan Morgan)

| Template | Status | Notes |
|----------|--------|-------|
| **home/home.html** | 🚧 | Recommender + trending working |
| **home/about.html** | 🚧 | Newly rewritten & complete, just needs styled |
| **home/contact.html** | ⏳ | Not implemented |
| **home/policies.html** | ⏳ | Not implemented |
| **home/our_story.html** | ⏳ | Redundant, might be removed. |

---

## 🛒 Seller Templates (Seller Dashboard)

| Template | Status |
|----------|--------|
| **seller/add_product.html** | 🚧 |
| **seller/dashboard.html** | 🚧 |
| **seller/edit_product.html** | 🚧 |
| **seller/my_products.html** | 🚧 |
| **seller/orders.html** | 🚧 |

(Functional backend; frontend styling pending.)

---

## 🏷️ Shop Templates (Dynamic Marketplace)

Old per-category templates have been **removed** in favour of the new dynamic category system.

| Template | Status | Notes |
|----------|--------|-------|
| **shop/product_page.html** | 🚧 | Fully functional product display + reviews |
| **shop/category_page.html** | 🚧 | Dynamic category listing + pagination |
| **shop/search_results.html** | 🚧 | Fully implemented search result UI |
| **shop/shop.html** | ❌ | Removed — no longer used |

Removed templates from repo:  
❌ shop/pc_parts/*.html  
❌ shop/games_accessories/*.html  
❌ shop/services/*.html

---

# 🗂️ Static Assets

| Directory | Status | Notes |
|-----------|--------|-------|
| **static/css/** | 🚧 | Frontend team currently styling pages |
| **static/images/** | 🚧 | Product uploads working; profile images unused |
| **static/js/** | 🚧 | Only contains `register.js` at the moment |