# Ironform — Gym & Strength Equipment E-Commerce Storefront

A responsive React + TypeScript + Tailwind CSS v4 e-commerce storefront built for gym equipment, strength hardware, athletic apparel, and recovery essentials. Ready to open and run directly in VS Code.

## Quick Start in VS Code

1. Extract this ZIP archive into a folder on your computer.
2. Open the extracted folder in VS Code (`File > Open Folder...` or run `code .`).
3. Open the VS Code integrated terminal (`Ctrl+` or `Cmd+``).
4. Install dependencies:

   ```bash
   npm install
   ```

5. Start the local development server:

   ```bash
   npm run dev
   ```

6. Visit `http://localhost:3000` in your browser.

## Available Scripts

- `npm run dev` — Start the Vite development server on port 3000
- `npm run build` — Create a production build in `dist/`
- `npm run preview` — Preview the production build locally
- `npm run lint` — Run TypeScript type checking (`tsc --noEmit`)

## Features Included

- Editorial split hero with calibrated studio photography
- Filterable & searchable product catalog (Strength, Racks & Benches, Apparel, Recovery)
- Product detail modal with variant selectors (weight/size), specs table, and reviews
- Persistent shopping bag with quantity steppers, free shipping meter ($150), and promo code (`IRON10` for 10% off)
- Multi-step drawer checkout supporting Card and Cash on Delivery (COD) with form validation
- Instant order confirmation receipt and persistent order history (saved in `localStorage`)
- Saved wishlist management
- Included `.vscode/settings.json` and `.vscode/extensions.json` for optimal VS Code setup

## Project Structure

```text
ironform-gym-ecommerce/
├── .vscode/
│   ├── extensions.json
│   └── settings.json
├── src/
│   ├── assets/images/        # Local studio product photography
│   ├── components/           # Modular React UI components
│   ├── data/products.ts      # Product catalog, specs & reviews
│   ├── types.ts              # Shared TypeScript interfaces
│   ├── App.tsx               # Main storefront layout & state
│   ├── index.css             # Tailwind CSS v4 configuration & typography
│   └── main.tsx              # React entry point
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## Customization Notes

- Edit products, prices, variants, and specs inside `src/data/products.ts`.
- Replace brand colors or font pairings in `index.html` and `src/index.css`.
- Cart, wishlist, and order history persist cleanly in browser `localStorage` with zero external backend required.
