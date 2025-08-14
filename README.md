
# SOC Mini Project — Client + Server Starter

This is a complete starter template for your Service-Oriented Computing mini project. It satisfies the key requirements:
- Frontend collects and aggregates data from **two public APIs** (Disease.sh COVID-19 + RestCountries).  
- Frontend displays the data and sends it to your backend via **AJAX** (fetch).  
- Backend (Node.js + Express) validates and stores data in **MongoDB**.  
- **OAuth 2.0 (Google)** login + **API Key** middleware protect the backend.  
- `/api/records` endpoint retrieves stored data.

## 1) Prerequisites
- Install **Node.js LTS** (v18+).  
- Create a free **MongoDB Atlas** cluster and copy the connection string (MONGODB URI).  
- Create **Google OAuth 2.0** credentials (Web Application):
  - Authorized JavaScript origins: `http://localhost:3000`
  - Authorized redirect URI: `http://localhost:3000/auth/google/callback`

## 2) Configure environment
Create `server/.env` from `server/.env.example` and fill values:
```
PORT=3000
MONGO_URI=your_mongodb_uri
SESSION_SECRET=change_this_secret
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_CALLBACK_URL=http://localhost:3000/auth/google/callback
APP_API_KEY=your_strong_random_api_key
```
Then open `client/app.js` and set your API key in the constant:
```js
const APP_API_KEY = "your_strong_random_api_key"; // must match server .env
```

## 3) Install & run
In a terminal:
```bash
cd server
npm install
npm start
```
Open `http://localhost:3000` in the browser, click **Login with Google**, enter a country (e.g., `Sri Lanka`), click **Fetch & Aggregate**, then **Submit to Server**.  
Check saved records at **View Saved Records**.

## 4) Project structure
```
soc-mini-project/
├─ client/
│  ├─ index.html
│  ├─ app.js
│  └─ styles.css
└─ server/
   ├─ .env.example
   ├─ package.json
   └─ src/
      ├─ server.js
      ├─ config/
      │  ├─ db.js
      │  └─ passport.js
      ├─ middleware/
      │  ├─ apiKey.js
      │  └─ ensureAuth.js
      ├─ models/
      │  ├─ Record.js
      │  └─ User.js
      └─ routes/
         ├─ api.js
         └─ auth.js
```

## 5) Notes
- This starter uses MemoryStore for sessions (fine for dev). For production, use a persistent store.
- Feel free to add more APIs (OpenWeatherMap, Travel Advisory, OpenAQ, etc.).
- The code is intentionally simple and heavily commented.
