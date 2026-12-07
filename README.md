# 🚗 CarPedia

A multi-page automotive encyclopedia website built with HTML, CSS, and JavaScript.
Created as a personal project combining a passion for cars with web development skills.

## 🔗 Live Demo
[View CarPedia](https://ioana2803.github.io/carPedia/)

## 📸 Pages & Features

### 🏠 Home
- Hero section with full-width image
- General history of the automobile
- Search bar to find car brands directly
- Fully responsive design (mobile, tablet, and desktop)

### 🏷️ Brands
- Dropdown navigation menu with all brands
- Card grid with image and description for each brand:
  Aston Martin, Audi, BMW, Bugatti, Dodge, Ferrari,
  Jaguar, Lamborghini, McLaren, Mercedes, Nissan,
  Pagani, Porsche, Rolls-Royce, Toyota, Volkswagen

### 🚘 Car Details
- Individual page for each brand
- Full-width hero image with brand name
- Brand history section
- Additional info cards with images

### 📰 News
- Fetches live automotive news via external API
- Fully functional when run locally with a valid API key

### 💬 Community
- Users can post and delete messages
- Custom username support
- Data is stored locally per user (localStorage)
- Backend/database integration possible in future versions

### 🏛️ Museums
- Cards with photos, location, and description
- Search by museum name or country
- Direct link to each museum's official website

### ℹ️ About
- Project introduction and motivation
- Technologies used
- Developer profile

## 🛠️ Built With
- HTML5
- CSS3
- JavaScript (Vanilla)
- External News API (local only)

## 🚀 Run Locally
1. Clone the repository:
   git clone https://github.com/Ioana2803/carPedia.git
2. Open `index.html` in your browser.

### 📰 News page setup
The News page uses [NewsAPI](https://newsapi.org) and needs your own free API key.
1. Create a free account on newsapi.org and copy your key.
2. Open `assets/js/news.js` and replace `YOUR_API_KEY` with your key:
   this.apiKey = "YOUR_API_KEY";
3. Run the site on a local server (for example, VS Code Live Server).

> ⚠️ Never commit your real API key to GitHub.


Open `index.html` in your browser.
> ⚠️ The News page requires a valid API key to function locally.
