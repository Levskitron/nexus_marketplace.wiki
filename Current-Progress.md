# 🚧 Current Progress & Status Tracker

This page provides a detailed, file-level status report for all key components of the Nexus Marketplace project.

## 🔑 Status Key

* ✅ **Complete:** Fully implemented, styled, and functional.
* 🚧 **In Progress:** Implementation started; functionality or styling is partial.
* ⏳ **Pending:** Scheduled but not yet started.

---

## ⚙️ Backend Files Status

The backend structure and core business logic are primarily handled by **Levi Mair**.

### Root Directory Files (`nexus_marketplace/`)

| File | Component Role | Status | Notes |
| :--- | :--- | :---: | :--- |
| `app.py` | Application Entry Point | ✅ | Flask app initialization and Blueprint registration are complete. |
| `config.py` | Configuration | ⏳ |  |
| `database.py` | Database Utilities | ✅ | Utility functions for database creation/seeding are ready. |
| `forms.py` | Web Forms | ⏳ |  |
| `models.py` | Database Schemas | 🚧 | Only users table is defined via SQLAlchemy models. |

### Blueprints Logic (`blueprints/`)

All routing logic is functional, with further business logic integration ongoing.

| Blueprint File | Module | Status | Owner |
| :--- | :--- | :---: | :--- |
| `auth/routes.py` | Registration/Login | 🚧 | Levi Mair (Backend) |
| `home/routes.py` | Static Pages | ⏳ | Levi Mair (Backend) |
| `shop/routes.py` | Marketplace Logic | ⏳ | Levi Mair (Backend) |
| `account/routes.py` | User Dashboard | ⏳ | Levi Mair (Backend) |

---

## 🖥️ Frontend Templates Status

Templates are organized by their respective Blueprints. The initial HTML structure for all pages was completed by **Levi Mair**, and is now being styled and finalized by the Front-End Developers.

### Core Templates (Levi Mair)

| Template File | Role | Status | Notes |
| :--- | :--- | :---: | :--- |
| `base.html` | Site-wide Layout | 🚧 |  |
| `navbar.html` | Site-wide Layout | 🚧 |  |
| `footer.html` | Site-wide Layout | 🚧 |  |

### Authentication Templates (Aidan Gibb)

| Template File | Page Owner | Status | Notes |
| :--- | :--- | :---: | :--- |
| `auth/register.html` | Aidan Gibb | 🚧 | Registration and login UI is complete and fully validated. |

### Account Templates (Aidan Gibb & Tristan Duffy)

| Template File | Page Owner | Status | Notes |
| :--- | :--- | :---: | :--- |
| `account/account.html` | Aidan Gibb | 🚧 | User profile editing and dashboard structure in progress. |
| `account/cart.html` | TBD | ⏳ | Cart logic integrated, styling pending assignment. |
| `account/order_history.html` | TBD | ⏳ | Logic integrated, front-end design pending. |
| `account/support.html` | Tristan Duffy | 🚧 | Support contact form styled and ready. |

### Home & Static Pages (Imdad Chaklader & Nathan Morgan)

| Template File | Page Owner | Status | Notes |
| :--- | :--- | :---: | :--- |
| `home/home.html` | Imdad Chaklader | 🚧 | Main landing page styling is underway, based on completed wireframes. |
| `home/about.html` | Nathan Morgan | 🚧 | Content and initial layout complete; minor styling adjustments remain. |
| `home/contact.html` | TBD | ⏳ | Basic contact form implementation required. |
| `home/policies.html` | TBD | ⏳ | Static legal text page pending content insertion. |

### Shop Marketplace Templates (Shop Blueprint)

| Template File | Category | Status | Notes |
| :--- | :--- | :---: | :--- |
| `shop/games_accessories/accessories.html` | Accessories | ⏳ | Display grid for accessories pending. |
| `shop/games_accessories/games.html` | Games | ⏳ | Display grid for games pending. |
| `shop/pc_parts/cpu.html` | CPU Listings | 🚧 | Basic product card layout established. |
| `shop/pc_parts/gpu.html` | GPU Listings | 🚧 | Basic product card layout established. |
| `shop/pc_parts/motherboard.html` | Motherboards | ⏳ | |
| `shop/pc_parts/power_supplies.html` | PSUs | ⏳ | |
| `shop/pc_parts/ram.html` | RAM Listings | ⏳ | |
| `shop/pc_parts/storage.html` | Storage Listings | ⏳ | |
| `shop/services/consultation.html` | Consultation | ⏳ | Service request form pending. |
| `shop/services/prebuilt.html` | Prebuilts | ⏳ | Gallery and configuration form pending. |
| `shop/services/repair_upgrade.html` | Repair/Upgrade | ⏳ | Service request form pending. |