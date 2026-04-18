# Forex Trade Alert Web App

## Project Overview

A real-time forex trade alert web application that allows users to monitor live market data across multiple asset classes and create custom price/condition-based alerts. Notifications are delivered via Telegram. The app uses Supabase for auth and persistence, iTick API for live market data, and ApexCharts for charting.

---

## Tech Stack

| Layer            | Technology                                |
|------------------|-------------------------------------------|
| Frontend         | React 18+, Vite, TypeScript, Tailwind CSS |
| Auth & Database  | Supabase (Auth, PostgreSQL, Realtime)     |
| Market Data      | iTick API (WebSocket + REST)              |
| Charts           | ApexCharts / react-apexcharts             |
| Notifications    | Telegram Bot API                          |
| State Management | Zustand (preferred) or React Context      |
| Routing          | React Router v6                           |
| HTTP Client      | Axios or native fetch                     |
| Form Handling    | React Hook Form + Zod                     |
| Language         | TypeScript (strict mode)                  |

---

## File Structure

```
forex-alert-app/
├── public/
│   └── favicon.ico
├── src/
│   ├── assets/                  # Static assets (logos, icons, images)
│   ├── types/
│   │   ├── alert.ts             # Alert, AlertHistory, AlertCondition types
│   │   ├── market.ts            # Tick, OHLCV, Asset, AssetType types
│   │   ├── user.ts              # Profile, TelegramConfig types
│   │   └── itick.ts             # iTick API response types
│   ├── components/
│   │   ├── ui/                  # Reusable primitive UI components
│   │   │   ├── Button.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Modal.tsx
│   │   │   ├── Badge.tsx
│   │   │   ├── Tooltip.tsx
│   │   │   └── Spinner.tsx
│   │   ├── layout/
│   │   │   ├── AppLayout.tsx    # Main authenticated layout wrapper
│   │   │   ├── Sidebar.tsx
│   │   │   ├── Topbar.tsx
│   │   │   └── AuthLayout.tsx
│   │   ├── charts/
│   │   │   ├── CandlestickChart.tsx
│   │   │   ├── LineChart.tsx
│   │   │   └── SparklineChart.tsx
│   │   ├── alerts/
│   │   │   ├── AlertCard.tsx
│   │   │   ├── AlertForm.tsx
│   │   │   ├── AlertList.tsx
│   │   │   └── AlertBadge.tsx
│   │   ├── market/
│   │   │   ├── TickerRow.tsx
│   │   │   ├── TickerTable.tsx
│   │   │   ├── AssetSearch.tsx
│   │   │   ├── PairSelector.tsx
│   │   │   └── MarketOverview.tsx
│   │   └── notifications/
│   │       ├── TelegramSetup.tsx
│   │       └── NotificationLog.tsx
│   ├── pages/
│   │   ├── auth/
│   │   │   ├── Login.tsx
│   │   │   ├── Register.tsx
│   │   │   └── ForgotPassword.tsx
│   │   ├── Dashboard.tsx        # Main market overview page
│   │   ├── Alerts.tsx           # Alert management page
│   │   ├── AssetDetail.tsx      # Deep-dive on a single asset/pair
│   │   ├── Settings.tsx         # User settings + Telegram config
│   │   └── NotFound.tsx
│   ├── hooks/
│   │   ├── useITick.ts          # iTick WebSocket connection hook
│   │   ├── useAlerts.ts         # Alert CRUD + evaluation logic
│   │   ├── useSupabase.ts       # Supabase client helpers
│   │   ├── useTelegram.ts       # Telegram notification hook
│   │   └── useMarketData.ts     # Consolidated market data hook
│   ├── services/
│   │   ├── itick.ts             # iTick REST + WebSocket service
│   │   ├── supabase.ts          # Supabase client init + helpers
│   │   ├── telegram.ts          # Telegram Bot API service
│   │   └── alertEngine.ts       # Alert condition evaluation engine
│   ├── store/
│   │   ├── authStore.ts         # Auth state (Zustand)
│   │   ├── marketStore.ts       # Live tick data store
│   │   └── alertStore.ts        # User alerts store
│   ├── lib/
│   │   ├── constants.ts         # App-wide constants
│   │   ├── formatters.ts        # Price, date, number formatters
│   │   └── validators.ts        # Zod schemas
│   ├── styles/
│   │   └── globals.css          # Tailwind directives + CSS variables
│   ├── App.tsx
│   ├── main.tsx
│   └── router.tsx               # Route definitions
├── .env.example
├── .env.local                   # Never commit — gitignored
├── .gitignore                   # Ignore node_modules, dist, etc.
├── index.html
├── tsconfig.json
├── tsconfig.node.json
├── vite.config.ts
├── tailwind.config.ts
├── postcss.config.js
└── GEMINI.md
```

---

## Environment Variables

All secrets are stored in `.env.local`. Never hardcode credentials.

```env
# Supabase
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key

# iTick API
VITE_ITICK_API_KEY=your-itick-api-key
VITE_ITICK_WS_URL=wss://stream.itick.io
VITE_ITICK_REST_URL=https://api.itick.io

# Telegram Bot
VITE_TELEGRAM_BOT_TOKEN=your-bot-token
```

---

## Market Data: iTick API

### Asset Categories

The app supports the following tradeable categories from iTick:

| Category                  | Examples                                                                  |
|---------------------------|---------------------------------------------------------------------------|
| **Forex Majors**          | EUR/USD, GBP/USD, USD/JPY, USD/CHF, AUD/USD, USD/CAD, NZD/USD             |
| **Forex Minors**          | EUR/GBP, EUR/JPY, GBP/JPY, AUD/JPY, EUR/AUD, etc.                         |
| **Forex Exotics**         | USD/TRY, USD/ZAR, USD/MXN, EUR/TRY, USD/SGD, etc.                         |
| **Precious Metals**       | XAU/USD (Gold), XAG/USD (Silver), XPT/USD (Platinum), XPD/USD (Palladium) |
| **Industrial Metals**     | Copper, Aluminum, Zinc, Nickel                                            |
| **Energies**              | WTI Crude Oil, Brent Crude, Natural Gas, Heating Oil                      |
| **Softs / Agriculturals** | Coffee, Sugar, Cotton, Cocoa, Wheat, Corn, Soybeans                       |
| **Global Indices**        | US30 (Dow), SPX500, NAS100, GER40, UK100, JPN225, HK50, AUS200            |

### iTick Service (`src/services/itick.ts`)

- Manage a single shared WebSocket connection per user session
- Subscribe/unsubscribe to symbol streams dynamically
- Reconnect automatically on disconnect with exponential backoff
- Dispatch tick events to the Zustand `marketStore`
- Use REST endpoints for historical OHLCV data (for charts)

### iTick Hook (`src/hooks/useITick.ts`)

```ts
const { subscribe, unsubscribe, isConnected } = useITick();
```

---

## Supabase Schema

### Tables

#### `profiles`
Extends Supabase Auth users.
```sql
id          uuid references auth.users primary key
full_name   text
telegram_chat_id  text
telegram_connected  boolean default false
created_at  timestamptz default now()
```

#### `alerts`
User-defined price/condition alerts.
```sql
id            uuid primary key default gen_random_uuid()
user_id       uuid references profiles(id) on delete cascade
symbol        text not null           -- e.g. "EURUSD", "XAUUSD"
asset_type    text not null           -- 'forex' | 'metal' | 'energy'     | 'index'        | 'soft'
condition     text not null           -- 'above' | 'below' | 'crosses_up' | 'crosses_down' | 'percent_change'
target_value  numeric not null
timeframe     text                    -- optional: '1m','5m','15m', '30m', '1h', '4h', '12h', '1d', '3d', '1w', '1mn'
is_active     boolean default true
triggered_at  timestamptz
notify_telegram  boolean default true
note          text
created_at    timestamptz default now()
```

#### `alert_history`
Log of every triggered alert.
```sql
id          uuid primary key default gen_random_uuid()
alert_id    uuid references alerts(id) on delete cascade
user_id     uuid references profiles(id)
symbol      text
triggered_price  numeric
triggered_at     timestamptz default now()
telegram_sent    boolean default false
```

### Row Level Security (RLS)

Always enable RLS on all tables. Users can only read/write their own rows:

```sql
-- Example for alerts table
alter table alerts enable row level security;
create policy "Users manage own alerts" on alerts
  for all using (auth.uid() = user_id);
```

---

## Alert Engine (`src/services/alertEngine.ts`)

The alert engine runs client-side, evaluating conditions on every incoming tick.

### Supported Condition Types

| Condition        | Description                                         |
|------------------|-----------------------------------------------------|
| `above`          | Price rises above `target_value`                    |
| `below`          | Price falls below `target_value`                    |
| `crosses_up`     | Price crosses `target_value` upward                 |
| `crosses_down`   | Price crosses `target_value` downward               |
| `percent_change` | Price moves ±N% from a baseline within a timeframe  |

### Evaluation Flow

1. On each tick from iTick WebSocket, `alertEngine.evaluate(tick)` is called
2. Engine checks all active alerts for the incoming symbol
3. If condition is met, mark alert as triggered in Supabase
4. Call `telegramService.sendAlert(alert, tick)` if `notify_telegram === true`
5. Insert a record into `alert_history`
6. Update local Zustand store

---

## Telegram Integration

### Setup Flow

1. User visits **Settings → Telegram**
2. App displays a unique deep-link: `https://t.me/YOUR_BOT?start=<user_id>`
3. User clicks the link and sends `/start` to the bot
4. Bot webhook (or polling) receives the message, extracts `chat_id`
5. App saves `telegram_chat_id` to the user's `profiles` row
6. `telegram_connected` flag is set to `true`

### Notification Message Format

```
🚨 *ALERT TRIGGERED*

📌 Symbol: EURUSD
📊 Condition: Price crossed above 1.0950
💰 Current Price: 1.0953
🕐 Time: 2025-11-14 09:32:01 UTC

_Note: "Watch this level for breakout"_
```

### Telegram Service (`src/services/telegram.ts`)

- `sendMessage(chatId, text)` — Send formatted Markdown message
- `sendAlertNotification(alert, tick)` — Composed alert notification
- Messages use Telegram MarkdownV2 formatting

---

## Charts: ApexCharts

Use `react-apexcharts` for all chart components.

### Chart Types Used

| Component          | Chart Type       | Use Case                                |
|--------------------|------------------|-----------------------------------------|
| `CandlestickChart` | candlestick      | OHLCV price history on AssetDetail page |
| `LineChart`        | line             | Price trend overview on Dashboard       |
| `SparklineChart`   | line (sparkline) | Mini price movement in TickerRow        |

### Chart Conventions

- Always use dark background (`#0f1117`) matching app theme
- Use `#00e5be` (teal/green) for bullish candles, `#ff4560` for bearish
- Charts must be responsive (`width: "100%"`)
- Show price on Y-axis, time on X-axis
- Add alert threshold line as annotation when viewing an asset with active alerts

---

## UI / Design System

### Aesthetic Direction

**Industrial terminal + trading desk aesthetic.** Think Bloomberg terminal meets modern dark SaaS:
- Near-black backgrounds (`#0a0c10`, `#0f1117`)
- Monospace or geometric sans-serif fonts (e.g. JetBrains Mono for prices, Geist or Sora for UI)
- Neon green/teal accents (`#00e5be`) for gains, red (`#ff4560`) for losses
- Tight data density — tables, tickers, badges
- Subtle grid lines and scan-line texture on backgrounds
- Glowing price badges on live tick updates (CSS pulse animation)

### Tailwind CSS Config

Extend `tailwind.config.ts` with:

```ts
import type { Config } from 'tailwindcss'

export default {
  content: ['./index.html', './src/**/*.{ts,tsx}'],
  theme: {
    extend: {
      colors: {
        brand: {
          teal:    '#00e5be',
          red:     '#ff4560',
          gold:    '#f5a623',
          bg:      '#0a0c10',
          surface: '#0f1117',
          border:  '#1e2230',
          muted:   '#4a5568',
        },
      },
      fontFamily: {
        mono: ['JetBrains Mono', 'monospace'],
        ui:   ['Sora', 'sans-serif'],
      },
    },
  },
} satisfies Config
```

### Component Conventions

- All UI primitives live in `src/components/ui/`
- Use `clsx` or `cn()` utility for conditional class merging
- Form components use React Hook Form + Zod for validation
- Loading states use skeleton screens, not just spinners
- Every interactive element has a hover AND focus-visible state

---

## Authentication Flow

1. Supabase Auth (email/password + optional OAuth)
2. On sign-in, session stored in Supabase client (persisted via localStorage)
3. `authStore.ts` initializes by calling `supabase.auth.getSession()`
4. Protected routes wrapped in an `<AuthGuard />` component
5. On first login, create a `profiles` row via Supabase trigger or client-side upsert

---

## State Management (Zustand)

### `authStore`
```ts
interface AuthStore {
  user: User | null
  session: Session | null
  profile: Profile | null
  isLoading: boolean
  signIn: (email: string, password: string) => Promise<void>
  signOut: () => Promise<void>
  fetchProfile: () => Promise<void>
}
```

### `marketStore`
```ts
interface MarketStore {
  ticks: Record<string, Tick>          // keyed by symbol
  watchlist: string[]
  updateTick: (symbol: string, tick: Tick) => void
  addToWatchlist: (symbol: string) => void
  removeFromWatchlist: (symbol: string) => void
}
```

### `alertStore`
```ts
interface AlertStore {
  alerts: Alert[]
  history: AlertHistory[]
  fetchAlerts: () => Promise<void>
  createAlert: (data: CreateAlertInput) => Promise<void>
  deleteAlert: (id: string) => Promise<void>
  toggleAlert: (id: string) => Promise<void>
}
```

---

## Key Development Rules

1. **Never commit `.env.local`** — Always use `.env.example` for reference
2. **All Supabase queries go through `src/services/supabase.ts`** — no inline client calls in components
3. **One WebSocket connection** — managed globally by `itick.ts`, not per-component
4. **Alert evaluation is client-side** — do not send every tick to a server
5. **All prices displayed with correct decimal precision** per asset type:
   - Forex: 5 decimal places (4 for JPY pairs)
   - Metals: 2 decimal places
   - Indices: 2 decimal places
   - Energies: 3 decimal places
6. **Realtime Supabase subscriptions** should be cleaned up on component unmount
7. **No hardcoded symbols** — pull instrument lists from iTick API on app init and cache in store
8. **Telegram chat_id must be validated** before saving to DB
9. **Alert notifications must be idempotent** — never fire twice for the same trigger event
10. **TypeScript strict mode is enabled** — no `any` types; use `unknown` + type guards where needed
11. **All shared types live in `src/types/`** — never define types inline in component files
12. **Use `satisfies` over `as`** for type assertions wherever possible
13. **Generate Supabase types** using the CLI (`supabase gen types typescript`) and keep in sync with schema changes

---

## TypeScript Configuration

### `tsconfig.json`
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    },
    "skipLibCheck": true
  },
  "include": ["src"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

### Key Type Files (`src/types/`)

**`market.ts`**
```ts
export type AssetType = 'forex' | 'metal' | 'energy' | 'index' | 'soft'

export interface Tick {
  symbol: string
  bid: number
  ask: number
  mid: number
  change: number
  changePct: number
  timestamp: string
}

export interface OHLCV {
  time: number
  open: number
  high: number
  low: number
  close: number
  volume: number
}
```

**`alert.ts`**
```ts
export type AlertCondition = 'above' | 'below' | 'crosses_up' | 'crosses_down' | 'percent_change'

export interface Alert {
  id: string
  user_id: string
  symbol: string
  asset_type: AssetType
  condition: AlertCondition
  target_value: number
  timeframe?: string
  is_active: boolean
  triggered_at?: string
  notify_telegram: boolean
  note?: string
  created_at: string
}

export type CreateAlertInput = Omit<Alert, 'id' | 'user_id' | 'triggered_at' | 'created_at'>
```

---

## Scripts

```bash
# Start dev server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Type check (no emit)
npm run type-check

# Lint
npm run lint
```

---

## Deployment Notes

- Deploy on **Vercel** or **Netlify** (static frontend)
- Set all `VITE_*` environment variables in hosting dashboard
- Telegram bot webhook should point to a serverless function or Supabase Edge Function
- Enable Supabase RLS on all tables before going to production
- Use Supabase Edge Functions for any server-side Telegram logic if bot polling is not used

---

## References

- [iTick API Docs](https://itick.io/docs)
- [Supabase Docs](https://supabase.com/docs)
- [ApexCharts React](https://apexcharts.com/docs/react-charts/)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Zustand](https://zustand-demo.pmnd.rs/)
- [React Hook Form](https://react-hook-form.com/)
- [Zod](https://zod.dev/)