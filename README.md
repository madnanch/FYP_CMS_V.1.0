<div align="center">
  <img src="logo.png" alt="Dolmen Clothes Logo" width="300"/>
</div>

# 👔 Clothes Management System (Dolmen Clothes)

A desktop **Clothes Management System** for clothing shops, built with **Python + Tkinter + SQLite**.
It manages clothing inventory by **target group (Men / Women / Kids)** and **season (Summer / Winter)**, handles sales and purchases with automatic stock updates, calculates profit automatically, and produces printable **daily, weekly, monthly, yearly and custom** reports using Python's `calendar` module.

---

## ✅ Proposal Requirement Mapping

| Proposal Requirement | Where it is implemented |
|---|---|
| **1. User Registration & Authentication** | First-run *Create Admin Account* (shop owner registers as System Admin); *Register here* link on login (admin-authorized); **Users** panel (admin registers / resets / deletes users); Login & Logout; salted password hashing |
| **2. Clothing Item Management** | **Inventory** panel → Add / Edit / Delete (soft-delete keeps history) |
| **3. Item Search** | Search bar on Inventory & Sales: by **Name, ID or Any attribute** + **Category** and **Season** filters + Low-stock filter |
| **4. Sales Management** | **New Sale** (POS) → stock deducted automatically in a single transaction; overselling prevented; receipt generated |
| **5. Purchase Management** | **Stock Entry** → purchased quantity added to inventory; purchase history recorded |
| **6. Stock Updates** | Stock changes **only** through sales and purchases (not editable by hand) |
| **7. Report Generation** | **Reports** panel → Daily / Weekly / Monthly / Yearly / Custom; sections: Stock, Sales, Purchases, Profit; **Save TXT / PDF** and **Print** |
| Calendar handling | `calendar.monthrange`, `calendar.weekday`, `calendar.month_name`, `calendar.TextCalendar` (reports.py, Reports panel) |
| Centralized data entry | Items & shop info are entered once and reused by Sales, Stock Entry, Reports, Receipts, Dashboard (`database.py` holds all business logic) |
| Automated profit calculation | Profit = (stored sale price − stored purchase price) × qty, recorded at sale time. Prices are never typed during a sale or purchase |
| Python standard libraries / no templates | `tkinter`, `sqlite3`, `calendar`, `datetime`, `hashlib`, `secrets`, `os`. Hand-coded UI, no drag-and-drop tools |

---

## 🚀 Features

### 🔐 Authentication & Roles
- **First-run setup:** if no admin exists, the shop owner registers as **System Admin**.
- **Register here:** new users can register from the login screen with **admin authorization**, or the admin registers them from the **Users** panel.
- **Admin:** full control: Dashboard, New Sale, Inventory, Stock Entry, Reports, Users, Settings.
- **Staff:** Dashboard and New Sale only (enforced on every navigation).
- Passwords stored as salted PBKDF2-SHA256 hashes; users can change their password in Settings.

### 📦 Inventory
- Add / Edit / Delete clothing items with **Category** (Men, Women, Kids) and **Season** (Summer, Winter, All Season).
- Validation of names, prices, stock; warning when sale price < purchase price.
- Low-stock rows highlighted in red; sortable columns.

### 🛒 Sales (POS)
- Search and filter the catalog, add items to the cart, change quantities, remove lines.
- Available quantity accounts for items already in the cart, so nothing can be oversold.
- Receipts include shop name, address, phone, terms and cashier (TXT always; PDF if `fpdf` is installed).

### 🚚 Stock Entry (Purchases)
- Select an item (filter by category). Stored prices and current stock are shown read-only.
- Total cost calculated automatically; recent purchases listed.

### 📊 Reports
- **Daily, Weekly (Mon–Sun), Monthly, Yearly, Custom** periods chosen with Year / Month / Day pickers and a mini calendar.
- **Stock:** total available stock, stock value, Category × Season breakdown, low-stock list.
- **Sales:** transactions, total items sold, revenue, item breakdown.
- **Purchases:** total items purchased, purchase cost, item breakdown.
- **Profit:** revenue, cost of goods sold, net profit, margin, profit per item.
- **Save as TXT / PDF** (saved in `reports/`) and **Print** to the default Windows printer.

### 🏠 Dashboard
- Total stock, today's revenue, today's profit (admin), low-stock alerts.
- Real sales chart for the last 7 days and a low-stock list.

---

## 🛠️ Tech Stack
- **Language:** Python 3.8+
- **GUI:** Tkinter / ttk (hand-coded)
- **Database:** SQLite3 (`clothes_system.db`, created automatically, upgraded safely from older versions)
- **Standard modules:** `calendar`, `datetime`, `sqlite3`, `hashlib`, `secrets`, `os`
- **Optional:** `fpdf` (PDF receipts and PDF report export). Without it the app uses TXT files.

## 📁 Project Structure
```
main.py        App window, login / registration, navigation and role checks
panels.py      Screens: Dashboard, Sales, Inventory, Stock Entry, Reports, Settings, Users
database.py    All business logic and SQL (stock, profit, users, reports)
reports.py     Calendar-based periods, report builder, TXT/PDF export, printing, receipts
components.py  Reusable styled widgets
config.py      Paths, categories, seasons, theme
tests/         unittest suite (core logic + GUI smoke test)
```

## 📦 How to Run
```bash
# optional, for PDF output
pip install fpdf

python main.py
```
On the first launch with a new database you will be asked to **create the admin account**.

## 🧪 Run Tests
```bash
python -m unittest discover tests -v
```

## 🏗️ Build Windows EXE (optional)
```bash
pip install pyinstaller
pyinstaller main.spec
```

---

**Developed by Adnan | Supervisor: Asadullah**
