# 📦 Inventory & Sales Management System

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)
![No Backend](https://img.shields.io/badge/No_Backend_Required-00C853?style=for-the-badge&logo=checkmarx&logoColor=white)
![Mobile Ready](https://img.shields.io/badge/Mobile_Ready-4A90D9?style=for-the-badge&logo=android&logoColor=white)

<br>

**ایک مکمل، مفت اور offline Inventory & Sales Management System**
<br>
دو versions — Excel Workbook اور Web Application

<br>

[🌐 Web App](#-web-application) • [📊 Excel Version](#-excel-version) • [✨ Features](#-features) • [📸 Screenshots](#-screenshots) • [📖 How to Use](#-how-to-use) • [🛠 Tech Stack](#-tech-stack)

</div>

---

## 🌟 Overview / تعارف

یہ project دو formats میں ہے:

| Version | File | Description |
|---------|------|-------------|
| 🌐 **Web App** | `inventory-app.html` | Browser میں چلنے والی complete app |
| 📊 **Excel** | `InventoryDashboard.xlsx` | Microsoft Excel workbook |

دونوں میں ایک جیسا data، formulas اور logic ہے — جو آپ کے لیے convenient ہو، وہ استعمال کریں!

---

## 🌐 Web Application

### فوری شروع
```
inventory-app.html کو browser میں کھولیں — بس!
کوئی installation نہیں، کوئی server نہیں
```

### کیوں یہ ایپ؟
- ✅ **مفت** — کوئی cost نہیں
- ✅ **Offline** — internet کے بغیر بھی کام کرتی ہے
- ✅ **Auto Save** — browser کے localStorage میں data محفوظ
- ✅ **Mobile & Desktop** — ہر device پر perfect
- ✅ **No Installation** — صرف ایک HTML file

---

## ✨ Features

### Core Features

| Feature | تفصیل |
|---------|--------|
| 📊 **Live Dashboard** | Real-time KPI cards، 4 interactive charts، alerts |
| 📦 **Product Management** | Products add/delete، categories، pricing |
| 📥 **Stock In Log** | سپلائی record، auto total cost calculation |
| 💰 **Sales Register** | فروخت record، auto profit، stock validation |
| 📈 **Inventory Tracking** | Live: Current Stock = Opening + In − Sold |
| 🏆 **Seller Performance** | ہر seller کی transactions، sales، profit، margin |
| 📋 **Category Summary** | Electronics، Furniture، Stationery breakdown |
| ⚠️ **Low Stock Alerts** | Critical (≤5) اور Low (≤15) stock alerts |

### Smart Features

| Feature | تفصیل |
|---------|--------|
| 🔍 **Global Search** | ہر page پر live search |
| 💾 **Auto Save** | ہر entry automatically browser میں save |
| ✅ **Stock Validation** | Stock کم ہو تو sale block |
| 🎨 **Color Coding** | Red = Critical، Yellow = Low، Green = Normal |
| 📱 **Responsive** | Mobile، tablet، desktop سب پر perfect |
| 📊 **4 Live Charts** | Chart.js سے interactive graphs |
| 🗑️ **Delete Records** | کوئی بھی record حذف کریں |
| 🔄 **Refresh** | ایک click سے سب update |

---

## 📸 Screenshots

### Dashboard Overview
![Dashboard](screenshots/01_dashboard_overview.png)
> **Main Dashboard** — 6 KPI cards، Low Stock Alerts، Seller Performance Summary، 4 Charts

### Sales by Product
![Sales Chart](screenshots/02_sales_by_product.png)
> ہر product کی total sales — interactive bar chart

### Sales by Seller
![Seller Pie](screenshots/03_sales_by_seller.png)
> Sellers کا sales distribution — doughnut chart

### Monthly Trend
![Trend](screenshots/04_monthly_trend.png)
> Sales اور Profit کا monthly trend — line chart

### Stock Distribution
![Stock](screenshots/05_stock_distribution.png)
> تمام products کا current stock — Red/Yellow/Green color coding

### Products Sheet
![Products](screenshots/06_products_sheet.png)
> Product master list — current stock auto-calculation

### Seller Performance
![Sellers](screenshots/07_seller_performance.png)
> Seller-wise performance metrics اور comparison

---

## 📂 Pages Guide

### 1. 🖥️ Dashboard
مرکزی overview — سب کچھ ایک نظر میں

**6 KPI Cards:**
| Card | کیا دکھاتا ہے |
|------|--------------|
| Total Products | کل registered products |
| Total Sales | کل revenue (Rs) |
| Total Profit | کل net profit (Rs) |
| Low Stock | stock ≤ 5 والے products |
| Stock Value | موجودہ stock کی قدر (purchase price پر) |
| Profit Margin | اوسط profit margin % |

**4 Interactive Charts:**
- Sales by Product (Bar)
- Sales by Seller (Doughnut)
- Stock Levels (Color-coded Bar)
- Profit Margin % (Bar)

---

### 2. 📦 Products
تمام products کی master list۔

| Column | تفصیل |
|--------|-------|
| ID | Auto-generated (P001، P002...) |
| Product Name | مصنوع کا نام |
| Category | Electronics / Furniture / Stationery / Other |
| Purchase Price | خریداری قیمت |
| Sale Price | فروخت قیمت |
| Opening Stock | ابتدائی مقدار |
| Stock In | کل آمد (auto) |
| Sales Out | کل فروخت (auto) |
| **Current Stock** | **Opening + In − Sold (live)** |

**Status:** 🔴 Critical (≤5) • 🟡 Low (6–15) • 🟢 OK (>15)

---

### 3. 📥 Stock In
سپلائی اور خریداری کا log۔

| Field | تفصیل |
|-------|-------|
| Date | آمد کی تاریخ |
| Product | Dropdown سے select |
| Qty Added | آنے والی مقدار |
| Supplier | سپلائر کا نام |
| Unit Cost | فی یونٹ قیمت |
| **Total Cost** | **Qty × Unit Cost (auto)** |

---

### 4. 💰 Sales
فروخت کا مکمل ریکارڈ۔

| Field | تفصیل |
|-------|-------|
| Date | فروخت کی تاریخ |
| Product | Dropdown سے select |
| Qty Sold | فروخت شدہ مقدار |
| Sale Price | فروخت قیمت (auto-fill) |
| Seller Name | بیچنے والے کا نام |
| **Total / Profit** | **Qty × Price اور Profit (auto)** |

**Smart Checks:**
- Sale Price automatically fill ہوتی ہے
- Profit real-time calculate ہوتا ہے
- Stock کم ہو تو sale block ہو جاتی ہے

---

### 5. 📊 Inventory
```
Current Stock = Opening Stock + Total Stock In − Total Sales
```
| Column | تفصیل |
|--------|-------|
| Product | نام اور ID |
| Opening | ابتدائی stock |
| Stock In | کل آمد |
| Sold | کل فروخت |
| **Current Stock** | **Live calculation** |
| Status | Critical / Low / Normal |
| **Stock Value** | **Current × Purchase Price** |

---

### 6. 🏆 Sellers
ہر seller کی performance report۔

| Column | تفصیل |
|--------|-------|
| Seller Name | نام |
| Transactions | کل sales entries |
| Units Sold | کل مقدار |
| Total Sales | کل revenue |
| Total Profit | کل profit |
| Avg Sale | اوسط فروخت |
| **Margin %** | **Color-coded badge** |

---

### 7. 📋 Categories
Category-wise مکمل تجزیہ — Grand Total row کے ساتھ۔

---

## 📖 How to Use

### نیا Product شامل کریں
```
Products → "+ Add Product" → Form بھریں → "Add Product"
```

### Stock In ریکارڈ کریں
```
Stock In → Date، Product، Qty، Supplier، Cost بھریں
Total Cost auto-calculate → "Add Supply"
```

### Sale ریکارڈ کریں
```
Sales → Product select کریں (price auto-fill)
Qty لکھیں → Profit real-time → Seller → "Record Sale"
```
> ⚠️ Stock کم ہو تو system خود block کرے گا

### Data Search کریں
```
اوپر search bar میں product/seller name لکھیں → live filter
```

---

## 💾 Data Storage

```
✅ Page reload    → data محفوظ
✅ Browser بند    → data محفوظ
✅ کل کھولیں     → data موجود
❌ Cache clear    → data حذف
❌ دوسرا browser  → الگ data
```

---

## 📊 Excel Version

Excel workbook میں شامل ہے:

| Sheet | تفصیل |
|-------|-------|
| Dashboard | KPI cards، 4 charts، alerts |
| Products | Product master list |
| StockIn | Supply log |
| Sales | Sales register |
| Inventory | SUMIFS calculations |
| SellerPerformance | Seller metrics |
| CategorySummary | Category breakdown |

**Excel Formulas Used:**
```excel
Current Stock    = Opening + SUMIFS(StockIn) - SUMIFS(Sales)
Total Sale       = Qty × Sale Price
Profit per Sale  = (Sale Price - Purchase Price) × Qty
Profit Margin %  = Total Profit / Total Sales
Stock Value      = Current Stock × Purchase Price
```

**Requirements:** Microsoft Excel 2016+ / LibreOffice Calc

---

## 🛠 Tech Stack (Web App)

| Technology | مقصد |
|-----------|------|
| **HTML5** | Structure اور layout |
| **CSS3** | Styling، animations، responsive |
| **Vanilla JavaScript** | Logic، calculations، data |
| **Chart.js 4.4** | Interactive charts |
| **Google Fonts** | Plus Jakarta Sans + JetBrains Mono |
| **localStorage API** | Browser data persistence |

> ⚡ کوئی framework نہیں — pure HTML/CSS/JS — کہیں بھی چلے گی

---

## 🎨 Design System

### Colors
```
Navy   #1E3A5F  — Sidebar، headers
Blue   #2E6DA4  — Buttons، links
Green  #2E7D32  — Profit، success
Orange #E65100  — Warnings
Red    #C62828  — Critical، danger
```

### Responsive
```
Desktop  > 768px  — Full sidebar layout
Mobile   ≤ 768px  — Hamburger menu
Small    ≤ 400px  — 2-column cards
```

---

## 📁 Repository Structure

```
InventoryDashboard/
│
├── 🌐 inventory-app.html        ← Web Application
├── 📊 InventoryDashboard.xlsx   ← Excel Version
├── 📖 README.md                 ← یہ documentation
│
└── 📸 screenshots/
    ├── 01_dashboard_overview.png
    ├── 02_sales_by_product.png
    ├── 03_sales_by_seller.png
    ├── 04_monthly_trend.png
    ├── 05_stock_distribution.png
    ├── 06_products_sheet.png
    └── 07_seller_performance.png
```

---

## 📊 Sample Data (Pre-loaded)

| Data | تعداد |
|------|-------|
| Products | 10 (3 categories) |
| Stock In Records | 10 entries |
| Sales Records | 15 entries |
| Sellers | 3 |
| Time Period | Jan–Mar 2025 |
| **Total Sales** | **Rs 9,93,800** |
| **Total Profit** | **Rs 2,92,100** |
| **Avg Margin** | **~29.4%** |

---

## 🔮 Roadmap

- [ ] 📤 Export to CSV/Excel
- [ ] 🖨️ Print Invoice / Receipt
- [ ] 📅 Date Range Filter
- [ ] ☁️ Google Sheets Sync
- [ ] 📱 PWA — phone پر install
- [ ] 🌙 Dark Mode
- [ ] 👤 Multi-user Login

---

## 🤝 Contributing

```bash
git clone https://github.com/zeeshansarwar1986/InventoryDashboard.git
# تبدیلی کریں اور Pull Request بھیجیں
```

---

## 📄 License

MIT License — آزادی سے استعمال، modify اور distribute کریں

---

<div align="center">

**👨‍💻 Zeeshan Sarwar**

[![GitHub](https://img.shields.io/badge/GitHub-zeeshansarwar1986-181717?style=for-the-badge&logo=github)](https://github.com/zeeshansarwar1986)

<br>

⭐ **اگر یہ project کام آئی تو Star ضرور دیں!** ⭐

Made with ❤️ for Pakistani small businesses

</div>
