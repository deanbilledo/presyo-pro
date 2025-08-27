# PresyoPro

A mobile-first Progressive Web App (PWA) for small food sellers and sari-sari stores in the Philippines to calculate product costs and suggested prices.

## Features

- **Product Costing & Pricing**: Input ingredients, packaging, labor, overhead, and target margin to auto-calculate suggested prices
- **Recipe Module**: Enter ingredient quantities + yield for batch cost and per-unit calculations
- **OPEX Tracker**: Input monthly expenses and calculate break-even sales needed
- **Mobile-First Design**: Optimized for phones with large tap targets and simple flows
- **Offline Support**: Works without internet using localStorage
- **PWA Installable**: Can be installed directly from the browser
- **VAT Support**: Default 12% VAT with exempt toggle
- **Smart Rounding**: Rounds prices to nearest 5 pesos

## 🚀 Quick Start

### Option 1: Local Server (Recommended)
1. **Start the local server:**
   ```bash
   # Windows: Double-click start-server.bat
   # Or run in command prompt:
   python -m http.server 8000
   ```

2. **Open your browser and go to:**
   ```
   http://localhost:8000
   ```

### Option 2: Direct File (Limited Functionality)
- Open `index.html` directly in browser
- ⚠️ PWA features and some functionality may not work properly

## How to Use

1. **Add a product**: Click "Add New Product" and fill in the details
2. **Add ingredients**: Click "Add Ingredient" and enter name, quantity, and cost
3. **Add packaging**: Click "Add Packaging" and enter packaging costs
4. **Set costs**: Enter labor and overhead costs
5. **Calculate**: Click "Calculate Price" to see suggested price
6. **Manage OPEX**: Use "Manage OPEX" to track monthly expenses

## File Structure

```
presyo-pro/
├── index.html          # Main app with embedded CSS and JavaScript
├── manifest.json       # PWA manifest for installation
├── sw.js              # Service worker for offline functionality
├── start-server.bat   # Windows batch file to start local server
└── README.md          # This file
```

## Troubleshooting

### CORS Error
If you see CORS errors, make sure you're accessing the app via `http://localhost:8000` and not opening the file directly.

### Remove Buttons Not Working
- Use the Debug Panel to test functionality
- Check browser console (F12) for error messages
- Make sure you're using a modern browser

### PWA Not Installing
- Access via local server (http://localhost:8000)
- Look for "Add to Home Screen" or install icon in browser
- Make sure you're using Chrome, Edge, or Safari

## Browser Support

- Chrome 70+
- Firefox 68+
- Safari 12.1+
- Edge 79+

## Data Storage

All data is stored locally in your browser using localStorage:
- Products and pricing data
- OPEX expenses
- App settings

## Hosting

This is a static app that can be hosted on:
- GitHub Pages (free)
- Netlify (free)
- Any static hosting service

## Customization

The app is built with plain HTML/CSS/JS, so you can easily:
- Modify the styling in the `<style>` section
- Add new features by editing the JavaScript
- Change default values in the `getSettings()` method

## License

This project is open source and available under the MIT License.
