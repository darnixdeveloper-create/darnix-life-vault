# DARNIX LIFE MANAGER

A complete, offline-first personal finance and life management web application built with **HTML5, CSS3, Vanilla JavaScript, Chart.js, LocalStorage sync, and Supabase (Auth + PostgreSQL)**. Default currency: **Tanzanian Shillings (TZS)**.

## Folder Structure
```
darnix-life-manager/
├── index.html          # Main application entry point (single-file bundle or modular host)
├── schema.sql          # Idempotent PostgreSQL schema, triggers, and Row Level Security policies
├── css/
│   └── style.css       # Dark navy glassmorphism theme, responsive drawer, print styles
├── js/
│   ├── config.js       # Supabase URL & Anon Key configuration
│   ├── utils.js        # XSS escaping, UUID v4, TZS formatting, CSV formula protection
│   ├── store.js        # Namespaced LocalStorage, mutation queue, UPSERT cloud sync
│   ├── auth.js         # Supabase Auth (Sign up, Login, Reset, Recovery) & Local Vault
│   ├── views-finance.js# Dashboard, Income, Expenses, Transaction History
│   ├── views-budget.js # Monthly Budgets & Savings Goals
│   ├── views-life.js   # Personal Goals & Notes/Plans
│   ├── views-reports.js# 3/6/12 Month Chart.js Reports & Settings
│   └── main.js         # Router, Theme Switcher, Mobile Drawer & Lifecycle
└── README.md
```

## Step-by-Step Supabase Setup
1. **Create a Supabase Project:** Go to [supabase.com](https://supabase.com), create a new project, and wait for the database to provision.
2. **Run `schema.sql`:**
   - Open **SQL Editor** in your Supabase Dashboard.
   - Paste the entire contents of `schema.sql` and click **Run**. (It is idempotent and safe to re-run.)
3. **Copy API Keys:**
   - Go to **Project Settings → API**.
   - Copy your **Project URL** and **anon / public key** (*never* use the `service_role` key in frontend code).
   - Paste them into `js/config.js` OR click **Configure Supabase** directly inside the app banner.
4. **Configure Auth Redirect URLs:**
   - Go to **Authentication → URL Configuration**.
   - Add your local URL (e.g., `http://localhost:5500`) and production deployment URL to **Site URL** and **Redirect URLs** so password recovery links work seamlessly.
5. **Run Locally:**
   - Serve the folder using any static server (e.g., `npx serve .`, Python `python3 -m http.server 8080`, or VS Code Live Server) and open in your browser.
6. **Deploy:**
   - Deploy directly as a static site on **Vercel, Netlify, Cloudflare Pages, or GitHub Pages** with zero build step.