# PromptMarket — AI Prompt Sharing & Marketplace

**PromptMarket** is a full-stack AI prompt discovery, sharing, and marketplace web application where creators publish structured, reusable prompts for ChatGPT, Claude, Gemini, and Midjourney, and users explore, bookmark, organize collections, and purchase premium prompts.

![PromptMarket Live Preview](./promptmarket-preview.png)

## 🔗 Live & Relevant Links

- **Live Website:** https://promptmarketbd.vercel.app *(also accessible via https://a-10-client-indol.vercel.app)*
- **Frontend Repository:** https://github.com/shahriarnayem/a-10-client
- **Backend API Repository:** https://github.com/shahriarnayem/a-10-server
- **Live Backend API:** https://a-10-server-nine.vercel.app

## 🛠️ Main Technologies Used

- **Frontend Framework:** Next.js 16 (App Router) & React 19
- **Styling:** Tailwind CSS v4 (`@tailwindcss/postcss`)
- **Authentication:** Firebase Authentication
- **Notifications:** React Toastify
- **Backend & Payments (`a-10-server`):** Node.js, Express 5, MongoDB, Stripe, Firebase Admin SDK, Helmet, Rate Limiting
- **Deployment:** Vercel

## ✨ Main Features

- **Public Prompt Catalog & Workflows:** Browse prompts by category, AI tool (ChatGPT, Claude, Gemini, Midjourney), popularity, and copy count.
- **Prompt Details & Creator Profiles:** Dedicated dynamic views for individual prompts (`/prompts`), curated collections (`/collections/[id]`), and creator pages (`/creators/[id]`).
- **Authentication & Route Protection:** Email/password login and registration powered by Firebase Auth with Next.js middleware and Auth Context route guards.
- **Creator & User Dashboard:** Protected `/dashboard` workspace featuring `add-prompt`, `my-prompts`, `bookmarks`, `collections`, `feed`, `notifications`, and `admin` moderation tools.
- **Premium Prompt Checkout:** Integrated `/payment` flow backed by Stripe checkout APIs on `a-10-server`.
- **SEO & Resilience:** Built-in Next.js `manifest.js`, `robots.js`, `sitemap.js`, plus custom `error.jsx` and `not-found.jsx` boundaries.

## 📦 Dependencies Used

**Runtime Dependencies (`package.json`):**
- `next` (`^16.3.3`) — App Router framework, routing, and SSR/CSR optimization
- `react` (`^19.2.8`) & `react-dom` (`^19.2.8`) — UI component rendering
- `firebase` (`^12.18.0`) — Client-side authentication and session tokens
- `react-toastify` (`^11.1.0`) — Toast notifications for user actions and errors

**Dev Dependencies:**
- `tailwindcss` (`^4`) & `@tailwindcss/postcss` (`^4`) — Utility-first styling
- `eslint` (`^9`) & `eslint-config-next` (`16.3.3`) — Linting and code quality

## 🤔 Why These Technologies Were Used

- **Next.js 16 (App Router):** Route groups (`(public)` and `(dashboard)`) keep marketing/catalog pages cleanly separated from authenticated dashboard layouts, while built-in `sitemap.js` and `robots.js` support search indexing out of the box.
- **Firebase Auth + Express/MongoDB Backend:** Firebase handles secure user authentication and ID token issuance on the client, allowing the decoupled Express 5 + MongoDB server (`a-10-server`) to focus on domain logic, database indexing, rate limiting, and Stripe payment verification.
- **Tailwind CSS v4:** Enables fast iteration on a cohesive dark-mode UI without maintaining separate CSS files for every component.

## 🧩 Challenges Faced & Problems Solved

- **Cross-Origin Auth & Serverless Token Verification:** Synchronizing Firebase client sessions with Next.js protected routes (`middleware`) and verifying auth tokens reliably on Vercel serverless functions (`a-10-server` pinned `firebase-admin`, `jose`, and `jwks-rsa` versions for serverless compatibility).
- **Decoupled Payment & Access Control:** Connecting the `/payment` checkout flow to Stripe on the backend so premium prompts and creator engagement metrics stay consistent and tamper-resistant.
- **Organizing Multi-Role Views:** Structuring creator tools, personal bookmarks, collections, feeds, and admin moderation cleanly under a unified `/dashboard` experience without bloating public catalog bundles.

## 💻 How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/shahriarnayem/a-10-client.git
   cd a-10-client
   ```
2. **Install dependencies:**
   ```bash
   npm install
   ```
3. **Configure environment variables:**
   Copy `.env.example` to `.env.local` and fill in your Firebase project keys and backend API URL (`a-10-server`):
   ```bash
   cp .env.example .env.local
   ```
4. **Start the development server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.
5. **Production build / lint:**
   ```bash
   npm run build
   npm run lint
   ```
