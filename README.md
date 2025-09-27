# Currency Converter

A simple, clean **Currency Converter** web app built with **HTML**, **CSS**, and **JavaScript** that uses a public currency exchange rates API. Perfect for demoing on GitHub — lightweight, mobile-friendly, and easy to extend.

---

## 🚀 Project Overview

This project converts amounts between different currencies using live exchange rates from a public API. It’s implemented as a static front-end app (no backend required), making it easy to host on GitHub Pages or any static hosting.

**Key ideas:**

* HTML for structure
* CSS for styling (responsive + accessible UI)
* JavaScript for fetching rates and performing conversions
* Uses a third-party API for live exchange rates

---

## 🎯 Features

* Convert between any two currencies supported by the API
* Live exchange rates (fetched on demand)
* Swap currencies with one click
* Simple, responsive UI
* Error handling for network/API issues

---

## 🧰 Tech Stack

* HTML5
* CSS3 (flexbox/grid, responsive)
* JavaScript (ES6+; `fetch` API)
* Exchange rates API (e.g., exchangerate.host, ExchangeRate-API, or any other free provider)

---

## 🔗 Live Demo

If you host on GitHub Pages, you can add a link here (e.g. `https://nipunsharma2003.github.io/Currency-Converter/`).

---

## 🧩 How to Use (Locally)

> This is a static project. No build step is required.

1. **Clone the repo**

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

2. **Open `index.html`** in your browser (double-click or `Open with Live Server` from your editor).

3. **(Optional)** If the API you choose requires an API key, add it to a file named `.env` (or paste it into the JS config as explained below).

---

## ⚙️ API Configuration

This project expects an exchange rates API. You can use any provider — here are two options:

* **[exchangerate.host](https://exchangerate.host)** — free and no API key required. Example endpoint:

```
https://api.exchangerate.host/convert?from=USD&to=EUR&amount=1
```

* **ExchangeRate-API / others** — if your chosen API requires an API key, store it in an `.env` or inside a config object in `app.js` (do NOT commit secrets to a public repo).

**Example fetch code (vanilla JS)**

```js
// Example function to convert amount using exchangerate.host
async function convertCurrency(from, to, amount) {
  const url = `https://api.exchangerate.host/convert?from=${from}&to=${to}&amount=${amount}`;
  const res = await fetch(url);
  if (!res.ok) throw new Error('Network response was not ok');
  const data = await res.json();
  // data.result contains the converted amount for exchangerate.host
  return data.result;
}
```

**If your API uses a key:**

```js
// Example using an API key (do not commit the apiKey in repo)
const API_KEY = '<YOUR_API_KEY>'; // prefer environment or host secrets
const url = `https://example-api.com/convert?apikey=${API_KEY}&from=${from}&to=${to}&amount=${amount}`;
```

---

## 🧭 UI / UX Suggestions

* Show a loading indicator while fetching
* Disable convert button while request in progress
* Show friendly error messages for network/invalid-currency cases
* Remember user's last selected currencies using `localStorage`
* Add keyboard accessibility and ARIA labels

---

## 📁 Suggested Folder Structure

```
currency-converter/
├─ index.html
├─ css/
│  └─ styles.css
├─ js/
│  └─ app.js
├─ assets/
│  └─ (icons, images)
├─ README.md
└─ .gitignore
```

---

## ✅ Example `index.html` snippets

**Basic HTML skeleton**

```html
<!-- minimal markup idea -->
<div class="converter">
  <input id="amount" type="number" value="1" min="0" />

  <select id="from-currency"></select>
  <button id="swap">⇄</button>
  <select id="to-currency"></select>

  <button id="convert">Convert</button>
  <div id="result"></div>
</div>
```

---

## 🔐 Security & Tips

* Never commit private API keys. Use environment variables or CI/CD secrets when deploying.
* For improved reliability, cache rates for a short time (e.g., 1 hour) and fall back to cached values if the API fails.

---

## 👥 Contributing

Contributions are welcome! Some ideas:

* Add historical charts for currency pairs
* Support offline mode using cached rates
* Improve UI: themes, access
