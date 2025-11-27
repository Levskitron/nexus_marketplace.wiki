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
| `app.py` | Application Entry Point | ✅ |  |
| `config.py` | Configuration | ⏳ |  |
| `database.py` | Database Utilities | ✅ |  |
| `forms.py` | Web Forms | ⏳ |  |
| `models.py` | Database Schemas | 🚧 |  |

### Blueprints Logic (`blueprints/`)

Some routing logic is functional, with further logic integration planned and ongoing.

| Blueprint File | Module | Status | Notes |
| :--- | :--- | :---: | :--- |
| `auth/routes.py` | Registration/Login | 🚧 |  |
| `home/routes.py` | Static Pages | ⏳ |  |
| `shop/routes.py` | Marketplace Logic | ⏳ |  |
| `account/routes.py` | User Dashboard | ⏳ |  |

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
| `auth/register.html` | Aidan Gibb | 🚧 |  |

### Account Templates (Aidan Gibb & Tristan Duffy)

| Template File | Page Owner | Status | Notes |
| :--- | :--- | :---: | :--- |
| `account/account.html` | Aidan Gibb | 🚧 |  |
| `account/cart.html` | TBD | ⏳ |  |
| `account/order_history.html` | TBD | ⏳ |  |
| `account/support.html` | Tristan Duffy | 🚧 |  |

### Home & Static Pages (Imdad Chaklader & Nathan Morgan)

| Template File | Page Owner | Status | Notes |
| :--- | :--- | :---: | :--- |
| `home/home.html` | Imdad Chaklader | 🚧 |  |
| `home/about.html` | Nathan Morgan | 🚧 |  |
| `home/contact.html` | TBD | ⏳ |  |
| `home/policies.html` | TBD | ⏳ |  |

### Shop Marketplace Templates (Shop Blueprint)

| Template File | Category | Status | Notes |
| :--- | :--- | :---: | :--- |
| `shop/games_accessories/accessories.html` | Accessories | ⏳ |  |
| `shop/games_accessories/games.html` | Games | ⏳ |  |
| `shop/pc_parts/cpu.html` | CPU Listings | ⏳ |  |
| `shop/pc_parts/gpu.html` | GPU Listings | ⏳ |  |
| `shop/pc_parts/motherboard.html` | Motherboards | ⏳ | |
| `shop/pc_parts/power_supplies.html` | PSUs | ⏳ | |
| `shop/pc_parts/ram.html` | RAM Listings | ⏳ | |
| `shop/pc_parts/storage.html` | Storage Listings | ⏳ | |
| `shop/services/consultation.html` | Consultation | ⏳ |  |
| `shop/services/prebuilt.html` | Prebuilts | ⏳ |  |
| `shop/services/repair_upgrade.html` | Repair/Upgrade | ⏳ |  |

## 🗺️ Sitemap 
Click on the sitemap to enlarge it to full resolution.
<a href="https://github.com/user-attachments/assets/edad3b0b-94dd-4396-8dfa-357fdb2e0a4e" target="_blank">
    <img src="https://github.com/user-attachments/assets/edad3b0b-94dd-4396-8dfa-357fdb2e0a4e" 
         alt="Nexus Marketplace Sitemap (Click to view full size)" 
         style="max-width: 100%; height: auto; display: block; margin: 0 auto;" />
</a>
Last updated on 26/11/2025.