# Noora Atelier — Women's Clothing E-Commerce Website

A clean, responsive 5-page women's clothing boutique storefront with **Home**, **Categories**, **Wishlist**, **About**, **Sign In**, **Shopping Bag checkout**, and an **Admin Panel** (dashboard analytics + Add/Edit/Delete products + order status management).

All 7 boutique lookbook images are already embedded inside `index.html`, so everything works right away with zero extra setup.

## How to Run in VS Code

1. Unzip this folder and open the `noora_atelier` folder in **VS Code** (`File → Open Folder...`).
2. Install the **Live Server** extension by Ritwick Dey (from the Extensions panel, `Ctrl+Shift+X`).
3. Right-click `index.html` and select **Open with Live Server**.
   - Your browser will open at `http://127.0.0.1:5500/index.html`.

### Alternative (No Extension Needed)
- Double-click `index.html` directly, or drag it into Chrome/Edge/Firefox.
- Or run a quick local server in the VS Code terminal:
  ```bash
  python -m http.server 8000
  ```
  Then visit `http://localhost:8000`.

## Notes
- Products, wishlist items, shopping bag, orders, and signed-in demo state are saved in browser `localStorage` so they persist across refreshes.
- Use the **Sign In** button in the header to test **Demo Customer** or **Demo Admin**, or go straight to the **Admin** tab to add new products.
- Styling, icons, and charts load from CDN (`tailwindcss`, `lucide`, `chart.js`), so keep an internet connection active for the full visual styling.
