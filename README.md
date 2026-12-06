
# 📱 65Mobiles — Smartphone Catalog & Comparison Website

**65Mobiles** is a fast, mobile-responsive smartphone discovery and side-by-side comparison web application built with zero external dependencies using single-file HTML5, CSS3, and Vanilla JavaScript.

---

## ✨ Key Features

- **Instant Live Search:** Filter smartphones in real time by model name, brand, chipset, camera setup, display, or battery capacity.
- **Smart Filtering & Sorting:**
  - Filter by **Brand** (`Vivo`, `Samsung`, `OnePlus`, `OPPO`, `Xiaomi`, `Apple`, `Realme`, `Nothing`).
  - Filter by **Category** (`Camera Beasts`, `Gaming & Performance`, `Battery Kings`, `Best Value`).
  - Filter by **Indian Price Brackets** (`Under ₹20,000` to `Above ₹70,000`).
  - Sort by **65Mobiles Spec Score** or **Price** (Low-to-High / High-to-Low).
- **Side-by-Side Comparison Matrix (Up to 3 Phones):**
  - Floating bottom comparison dock with quick add/remove controls.
  - Automatic spec-winner highlights (**Lowest Price**, **Top Score**, **Biggest Battery**, **Fastest Charge**, **120Hz Smooth**).
  - **Highlight Differences Only** toggle to isolate key spec gaps.
- **Full Specification Modal:** Detailed hardware breakdown, estimated No-Cost EMI, and *Why Buy / Things to Consider* pros and cons.
- **Persistent Wishlist (`localStorage`):** Save favorite smartphones directly in the browser without requiring a backend database.

---

## 📂 Project Structure

```text
65mobiles/
├── index.html      # Complete single-file application (HTML, CSS, JS, and catalog data)
├── vercel.json     # Optional static hosting & caching configuration
└── README.md       # Project documentation
