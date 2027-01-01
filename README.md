# 🛒 ShopNova – Premium E-Commerce Website

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

A modern, responsive **online store front page** built with HTML, Tailwind CSS (CDN) and vanilla JavaScript. It has a hero banner, category tiles, a sale countdown, a product grid with cart and wishlist counters, customer reviews, a newsletter form and a dark mode. No build step and no backend: open `index.html` and it runs.

## 📑 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🕹 How to Use](#-how-to-use)
- [🚀 Getting Started](#-getting-started)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- 🦸 **Hero banner** with a gradient headline, two call-to-action buttons, store stats and floating "Free Delivery" / "Secure Payment" cards.
- 🗂 **Shop by Category:** four photo tiles (Fashion, Electronics, Home Decor, Accessories) with a zoom on hover.
- ⏰ **Summer Sale banner** with a live days / hours / minutes / seconds countdown.
- 🛍 **Featured Products:** eight products rendered from a JavaScript array, four at a time, with previous / next buttons.
- 🏷 **Product cards** with a discount, "New" or "Hot" badge, star rating, old and new price, **Add** to cart and a wishlist heart.
- 🔔 **Cart and wishlist counters** in the header, plus an "Added to cart!" toast.
- 💬 **Customer reviews** section with ratings and avatars.
- 🌗 **Dark and light mode**, following the system setting and remembered in `localStorage`.
- ✨ **Scroll animations** with AOS and a back-to-top button.
- 📱 **Responsive layout** with a hamburger menu on small screens.

## 📸 Screenshots

### 🖥 Desktop

| Hero | Shop by Category |
| :---: | :---: |
| ![Hero](./screenshots/desktop-hero.webp) | ![Shop by Category](./screenshots/desktop-categories.webp) |

| Product added to cart | Dark mode |
| :---: | :---: |
| ![Product added to cart](./screenshots/desktop-add-to-cart.webp) | ![Dark mode products](./screenshots/desktop-dark-products.webp) |

| Customer reviews | Footer and newsletter |
| :---: | :---: |
| ![Customer reviews](./screenshots/desktop-testimonials.webp) | ![Footer](./screenshots/desktop-footer.webp) |

### 📱 Mobile (390 px)

| Hero | Menu open |
| :---: | :---: |
| <img src="./screenshots/mobile-hero.webp" alt="Mobile hero" width="260"> | <img src="./screenshots/mobile-menu.webp" alt="Mobile menu" width="260"> |

## 🕹 How to Use

1. 🏠 Open the page and scroll through the hero, categories and the sale banner.
2. 🛍 In **Featured Products**, use the ‹ › buttons to see the next four products.
3. 🛒 Press **Add** on a card: the cart counter goes up and a toast names the product.
4. ❤️ Press the heart on a card to add it to the wishlist (press again to remove it).
5. 🌙 Press the moon / sun button in the header to switch the theme.

The cart, wishlist, search field and "Quick View" are front-end demos: there is no checkout or backend.

## 🚀 Getting Started

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Iqbolshoh/html-ecommerce-website.git
cd html-ecommerce-website
```

### 2️⃣ Run it

Open `index.html` in a browser, or serve the folder with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

An internet connection is needed: Tailwind CSS, Font Awesome, Google Fonts, AOS and the product photos (Unsplash) load from CDNs.

## 🗂 Structure

```
html-ecommerce-website/
├── index.html          # The whole page: header, hero, categories, sale, products, reviews, footer
├── assets/
│   ├── style.css       # Custom styles: product card effects, toast, scrollbar
│   └── script.js       # Product data, cart / wishlist, paging, theme, menu, countdown
├── screenshots/        # Pictures used in this README
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

- 🧱 **HTML5** for the page structure.
- 🎨 **Tailwind CSS** (Play CDN) with a custom colour and font config, plus a small `style.css`.
- ⚙️ **Vanilla JavaScript** for products, cart, wishlist, theme and the countdown.
- ✨ **[AOS](https://michalsnik.github.io/aos/)** for scroll animations.
- 🔣 **[Font Awesome 6](https://fontawesome.com)** icons and **Poppins / Inter** from Google Fonts.

## 🤝 Contributing

Contributions are welcome! 💡 A few ideas:

- 🛒 a cart drawer with quantities and a total;
- 🔍 a working product search and category filter;
- 👀 a Quick View modal for each product.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/my-idea`.
3. Commit, push and open a pull request.

## 📄 License

[MIT](LICENSE) © 2026 Iqbolshoh Ilhomjonov. Product and category photos are from [Unsplash](https://unsplash.com); avatars from [pravatar.cc](https://pravatar.cc).

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
