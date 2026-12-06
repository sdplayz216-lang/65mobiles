# 📱 65Mobiles — Smartphone Finder, Spec Scores & Mobile News

**Live Domain:** [https://65mobile.vercel.com](https://65mobile.vercel.com)

**65Mobiles** is a fast, single-file smartphone discovery, side-by-side comparison, and tech news web application modeled after modern Indian mobile portals—built with zero external dependencies using HTML5, CSS3, and Vanilla JavaScript.

---

## ✨ Key Features

- **"Let's Find A Mobile" Interactive Finder:** Filter 5G smartphones using a live **Max Budget slider (`₹15,000 – ₹1,00,000`)**, quick feature pills (`50MP+ / Periscope Camera`, `5500mAh+ Battery`, `Flagship Gaming CPU`, `Best Value`), and brand chips.
- **65Mobiles Spec Scores & 4-Block Spec Cards:** Every smartphone displays an overall Spec Score badge, a 4-part hardware summary (`Performance`, `Display`, `Camera`, `Battery`), and detailed category score bars inside the Full Specs modal.
- **Popular Comparisons & Side-by-Side Matrix:** Launch 1-tap head-to-head matchups (`Vivo V80 5G vs OnePlus 13R 5G`, `Galaxy S25 vs iPhone 16`, etc.) or compare up to 3 phones with automatic **Lowest Price** / **Top Score** highlights and a **Highlight Differences Only** toggle.
- **Latest Mobile News, Launches & Reviews:** Filterable news hub (`Launches`, `Reviews`, `Leaks & Rumors`, `Price Drops`) with a full-article reader modal, WhatsApp story sharing, and an in-browser news publisher.
- **In-Browser Admin (`+ Add Phone / News`):** Add new smartphone listings, publish mobile news stories, and set your store's WhatsApp number in `localStorage` without editing code.
- **EMI & Exchange Calculator + WhatsApp Store Desk:** Calculate 0% No-Cost EMI with old-phone exchange deductions and send instant smartphone, accessory, or repair enquiries on WhatsApp.
- **Bilingual (English & ಕನ್ನಡ) + Light/Dark Mode:** Instant language and theme switchers persisted in `localStorage`.

---

## 📂 Repository Structure

```text
65mobiles/
├── index.html      # Complete single-file web app (UI, styles, catalog, news & logic)
├── vercel.json     # Vercel routing, security headers & cache configuration
├── sitemap.xml     # Search engine sitemap for 65mobile.vercel.com
├── robots.txt      # Crawler rules pointing to sitemap.xml
└── README.md       # Project overview & deployment instructions
