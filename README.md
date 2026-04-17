# Salesforce Landing Page Clone (HTML + CSS)

## Project Overview
This is a simple front-end project where I tried to recreate a Salesforce-style landing page using only HTML and CSS.  
The goal was not to copy everything perfectly, but to understand how real websites are structured and how layouts are built in practice.

---

## What I Focused On
- Building a clean layout from scratch  
- Understanding how sections are divided on real websites  
- Practicing alignment using flexbox  
- Making the UI look structured and readable  

---

## File Structure
- `index.html` → contains the full structure of the webpage  
- `style.css` → contains all the design and layout styling  

---

## How the Page is Built

### Navbar Section
- Created a top navigation bar with logo, menu items, contact info, and buttons  
- Used `position: fixed` so it stays at the top while scrolling  
- Faced overlap issue → solved it using a **fake header div** (simple but practical fix)

---

### First Section (Landing Area)
- Divided into two parts:
  - Left side → heading, description, buttons  
  - Right side → image  
- Used flexbox to align both sections side by side  

- Added a top strip for announcement to make it look more real  

---

### Buttons
- Created using simple divs with padding and borders  
- One button is clickable using anchor tag  
- Added hover effects for better interaction  

---

### Tagline Area
- Centered text using flexbox  
- Used to highlight the main message  

---

### Second Section (Cards)
- Created 3 cards to show different levels (like real product sections)  
- Each card has:
  - Image  
  - Small label  
  - Title  
  - Description  
  - Link  

- Used flexbox to align all cards in one row  

---

## CSS Understanding (In Simple Words)

### Reset
Removed default spacing so design starts clean
```css
*{
    margin: 0;
    padding: 0;
}
