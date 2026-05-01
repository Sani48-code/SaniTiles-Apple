# 🪨 SaniTiles
### Your Space. Your Style.

> A premium tile gallery web application where users can explore, search, and discover curated ceramic, porcelain, marble, and stone tiles.

![SaniTiles Banner](https://images.unsplash.com/photo-1618221195710-dd6b41faaea6?w=1200&h=400&fit=crop)

---

## 🌐 Live URL

### 🔗 [https://sani-tiles-apple.vercel.app](https://sani-tiles-apple.vercel.app)

---

## ✨ Key Features

- 🏠 **Hero Banner** — "Discover Your Perfect Aesthetic" with Browse Now button
- 📢 **Marquee Ticker** — Scrolling new arrivals and announcements
- 🎠 **SwiperJS Carousel** — Featured tiles with smooth sliding animation
- 🔍 **Search & Filter** — Search tiles by name, filter by category
- 🖼️ **Tile Gallery** — 20+ premium tiles with high-res images
- 🔐 **Authentication** — Email/password + Google OAuth via BetterAuth
- 👤 **User Profile** — View and update name & profile photo
- 🔒 **Protected Routes** — Private pages for authenticated users only
- 💾 **Wishlist** — Save favorite tiles to local wishlist
- 📤 **Share** — Share tile links via Web Share API or clipboard
- 💀 **Loading Skeletons** — Smooth loading experience on all pages
- 🚫 **Custom 404** — Beautiful not-found page
- 📱 **Fully Responsive** — Mobile, tablet, and desktop

---

## 🖥️ Pages

| Page | Route | Access |
|------|-------|--------|
| Home | `/` | Public |
| All Tiles Gallery | `/all-tiles` | Public |
| Login | `/login` | Public |
| Register | `/register` | Public |
| Tile Detail | `/tile/[id]` | 🔒 Private |
| My Profile | `/my-profile` | 🔒 Private |

---

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| **Next.js 14** (App Router) | Framework |
| **JavaScript** (ES6+) | Language |
| **Tailwind CSS v4** | Styling |
| **shadcn/ui** | UI Components |
| **BetterAuth** | Authentication |
| **MongoDB Atlas** | Database |
| **SwiperJS** | Tile Carousel |
| **Framer Motion** | Animations |
| **React Hook Form** | Form Handling |
| **React Hot Toast** | Notifications |
| **Lucide React** | Icons |

---

## 📦 NPM Packages Used

```json
"better-auth": "^1.x.x",
"mongoose": "^8.x.x",
"swiper": "^11.x.x",
"framer-motion": "^11.x.x",
"react-hook-form": "^7.x.x",
"react-hot-toast": "^2.x.x",
"lucide-react": "^0.4x.x",
"react-icons": "^5.x.x",
"embla-carousel-react": "^8.x.x"
```

---

## 🔐 Environment Variables

Create a `.env.local` file in the root directory:

```env
MONGODB_URI=your_mongodb_connection_string
BETTER_AUTH_SECRET=your_32_character_secret
NEXT_PUBLIC_BETTER_AUTH_URL=http://localhost:3000
GOOGLE_CLIENT_ID=your_google_oauth_client_id
GOOGLE_CLIENT_SECRET=your_google_oauth_client_secret
```

---

## 🚀 Run Locally

**1. Clone the repository**
```bash
git clone https://github.com/Sani48-code/SaniTiles-Apple.git
cd SaniTiles-Apple
```

**2. Install dependencies**
```bash
npm install
```

**3. Set up environment variables**
```bash
cp .env.example .env.local
# Fill in your actual values
```

**4. Run the development server**
```bash
npm run dev
```

**5. Open in browser**
```
http://localhost:3000
```

---


## 👨‍💻 Author

**Sani**
- GitHub: [@Sani48-code](https://github.com/Sani48-code)

---

> Built with ❤️ as part of a Next.js web development assignment.