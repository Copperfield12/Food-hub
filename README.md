# 🍽️ FoodHub — Local Setup Guide

## Requirements
- **Node.js** (version 18 or higher)  
  Download from: https://nodejs.org (choose the LTS version)

---

## Steps to Run

### 1. Open a terminal in this folder
- **Windows**: Right-click inside the `foodhub` folder → "Open in Terminal"  
- **Mac**: Right-click the folder → "New Terminal at Folder"

### 2. Install dependencies
```bash
npm install
```
This downloads React, Vite, and the icon library. Only needed once.

### 3. Start the app
```bash
npm run dev
```

### 4. Open in browser
Visit: **http://localhost:5173**

---

## Demo Login (Restaurant Portal)
| Email | Password | Restaurant |
|-------|----------|------------|
| nairobi@pizzahouse.com | pizza123 | Nairobi Pizza House |
| admin@burgerbarn.com | burger123 | Burger Barn Nairobi |
| hello@sakurasushi.com | sushi123 | Sakura Sushi Bar |

---

## To Stop the App
Press `Ctrl + C` in the terminal.

## To Rebuild for Production
```bash
npm run build
```
