# 🛍️ Product Listing App

A simple product listing web app built with **Next.js** and **TypeScript**.  
This project was created as part of a **technical interview assignment** to demonstrate frontend development skills, clean architecture, and performance optimization.

---

## ⚙️ Technical Specifications

**Tech Stack**
- ⚡️ Next.js (App Router)
- 🧩 TypeScript
- 🎨 Tailwind CSS
- 💎 Lucide React (icons)
- 🌐 DummyJSON API — [https://dummyjson.com/docs/products]

**Requirements Implemented**
- ✅ List of products (title, description, price, image)
- ✅ Product detail page with image carousel & availability badge
- ✅ Filter by category
- ✅ Sort by price (ascending / descending)
- ✅ Loading time optimization (explained below)

---

## 🚀 Performance & Optimization

To reduce loading times and improve performance metrics like **TTFB**, **FCP**, and **TTI**:

1. **Static Generation (SSG)**  
   Pre-rendered pages using `generateStaticParams()` to serve faster initial responses.

2. **Next.js Image Optimization**  
   Product images use `<Image>` from `next/image` — automatically lazy-loaded and resized.

3. **Server Components**  
   Product fetching runs on the server for lighter client-side bundles.

4. **Lightweight Dependencies**  
   Only essential libraries are used to keep bundle size small and render fast.

---

## 🧠 My Thought Process

When building this app, I focused on:
- Keeping the code **modular** and **maintainable**
- Separating logic and UI layers (`lib/api.ts`, `components/`, `app/`)
- Using **TypeScript** for better type safety
- Optimizing rendering speed using **Next.js App Router features**

I tried to balance **clean structure**, **readable code**, and **good UX** — while keeping everything lightweight.

---

## 🧩 Project Structure

project/
├── app/
│ ├── page.tsx → Product list page
│ ├── products/[id]/page.tsx → Product detail page
│ └── layout.tsx → Root layout
│
├── components/
│ ├── product-card.tsx
│ ├── product-carousel.tsx
│ ├── product-filters.tsx
│ └── ui/ → Reusable UI components
│
├── lib/
│ └── api.ts → API fetch functions
│
├── hooks/
│ └── use-toast.ts
│
├── types/
│ └── product.ts
│
├── .env → API base URL
└── package.json

## 🧩 How to Run Locally

# Clone the project
git clone https://github.com/zaidanrafif/Frontend-Task-Zaidan.git
cd product-listing

# Install dependencies
npm install

# Start development server
npm run dev


App runs at http://localhost:3000

📈 Possible Improvements

- If I had more time, I’d like to:
- Add pagination or infinite scroll
- Implement caching (React Query or SWR)
- Add skeleton loading states
- Write basic unit tests for components

🪪 Author

Built by Zaidan — Frontend Developer 💻
Always open to feedback and collaboration 🚀