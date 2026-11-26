# 🪙 Penny — your playful expense tracker

A tactile, fun personal expense tracker. Track spending by category and payment type, split bills with friends, set budgets that fill like water glasses, log investments, and keep tabs on money owed to you — all in ₹ with a bouncy, playful feel.

![Penny screenshot placeholder](public/logo.svg)

## ✨ Features

- **Today dashboard** — a Money Mood Ring that reacts to your spending (😌 calm → 😱 over budget), animated ₹ counters, streak badges
- **Add expenses in seconds** — chunky keypad, 9 emoji categories, 4 payment types (Cash / Debit / Credit / UPI), coin-drop sound + confetti on save
- **Split expenses** — divide a bill among N people, then tap "+1 paid" each time someone pays you back. Your net expense drops automatically.
- **Credit tracker** — log money you've lent to people, mark it repaid when they pay you back
- **Investments** — dedicated "Invest" category with subtypes: Stocks, Gold/Silver, SIP, RD, FD
- **Budgets** — set monthly caps per category; watch them fill up like a glass of water
- **Insights** — pie chart by category, bar chart by payment, 14-day trend, month-over-month compare
- **History** — all transactions grouped by day, with filters and sort
- **Dark mode** — warm cream light theme, cozy dark theme
- **Sound effects** — coin-drop on save, ticks on taps (toggleable)

## 🚀 Run it on your computer

### What you need first (prerequisites)

1. **Node.js** version 18 or newer — download from https://nodejs.org/ (pick the "LTS" button). This installs `npm` too.
   - To check if you have it: open Terminal (Mac) or Command Prompt (Windows) and type `node -v`. You should see a version number like `v20.x.x`.

2. **Git** — download from https://git-scm.com/downloads (needed to clone from GitHub, but NOT needed just to run the project).

### Steps

1. **Download/clone the project** to your computer.

2. **Open Terminal / Command Prompt** in the project folder.
   - Mac: right-click the folder in Finder → "New Terminal at Folder"
   - Windows: in the folder's address bar, type `cmd` and press Enter

3. **Install dependencies** (this downloads all the libraries the app needs — takes 1-2 minutes):
   ```bash
   npm install
   ```
   *(If you have [Bun](https://bun.sh) installed, you can use `bun install` instead — it's faster.)*

4. **Set up the database file**:
   ```bash
   npm run db:push
   ```
   This creates a SQLite database file at `db/custom.db`. It's a local file — your expenses live there.

5. **Start the app**:
   ```bash
   npm run dev
   ```

6. **Open your browser** to http://localhost:3000

That's it! Penny is running with sample data (categories, expenses, splits, credits, investments) so you can explore right away. Add your own expenses, toggle dark mode, split bills, log investments.

> **Good to know:** The app auto-creates 9 default categories + sample data on first open (when the database is empty). Once you add your own data, it stays — the sample data never reappears. To start completely fresh, delete `db/custom.db` and run `npm run db:push` again.

## 📂 How your data is stored

- Your expenses, categories, budgets, and credits live in a single file: `db/custom.db`
- This is a **SQLite** database — basically a single file on your computer
- Nothing is sent to the cloud. Your data stays on your machine.
- To back up your data: just copy the `db/custom.db` file somewhere safe.
- To start fresh: delete `db/custom.db`, then run `npm run db:push` again.

## 🛠️ Tech stack (for the curious)

- **Next.js 16** (React 19) — the web framework
- **TypeScript** — type-safe JavaScript
- **Tailwind CSS 4** + **shadcn/ui** — styling and components
- **Prisma** + **SQLite** — database
- **Framer Motion** — animations
- **Recharts** — charts
- **next-themes** — dark mode
- **Zustand** — state management

## 📁 Project structure

```
penny/
├── prisma/
│   └── schema.prisma       # Database schema (Category, Expense, Credit models)
├── public/                  # Static files (logo, etc.)
├── scripts/
│   └── seed.ts             # Sample data loader
├── src/
│   ├── app/
│   │   ├── api/            # Backend API routes (expenses, credits, stats, etc.)
│   │   ├── globals.css     # Global styles + theme colors
│   │   ├── layout.tsx      # Root layout (fonts, theme provider)
│   │   └── page.tsx        # Main app page (all 5 tabs)
│   ├── components/
│   │   ├── penny/          # Penny-specific components
│   │   │   ├── charts/     # Pie, bar, line, month-compare charts
│   │   │   ├── views/      # Today, Credit, Insights, Budgets, History views
│   │   │   ├── animated-number.tsx
│   │   │   ├── budget-bar.tsx
│   │   │   ├── confetti.tsx
│   │   │   ├── expense-form.tsx
│   │   │   ├── money-mood-ring.tsx
│   │   │   ├── tab-nav.tsx
│   │   │   ├── theme-toggle.tsx
│   │   │   └── transaction-item.tsx
│   │   ├── theme-provider.tsx
│   │   └── ui/             # shadcn/ui components (buttons, dialogs, etc.)
│   └── lib/
│       ├── constants.ts    # Categories, payment types, split math
│       ├── db.ts           # Database client
│       ├── format.ts       # ₹ formatting, date helpers
│       ├── sound.ts        # Coin-drop + tick sounds
│       ├── store.ts        # Zustand state (active tab, sound toggle)
│       └── types.ts        # TypeScript types
├── .env.example             # Copy this to .env and set your DATABASE_URL
├── .gitignore
├── package.json
└── README.md
```

## ❓ Troubleshooting

**"Cannot read properties of undefined (reading 'findMany')"**
→ Run `npm run db:push` again. The database schema needs to match the code.

**Port 3000 is already in use**
→ Another app is using port 3000. Either close it, or start Penny on a different port: `npm run dev -- -p 3001`

**The page is blank / shows an error**
→ Check the terminal where `npm run dev` is running for error messages. Most common cause: forgot to run `npm install` or `npm run db:push`.

**Dark mode doesn't persist after reload**
→ Make sure your browser allows localStorage (private/incognito mode blocks it).

## 📜 License

This project is yours to use, modify, and share. Have fun with it!

---

Made with 🪙 by you, with a little help from Penny.
