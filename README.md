# Vision-H — Real Estate & Investment Platform (Douala)

Vision-H is a modern real estate web platform tailored for land sales and investment opportunities in Douala, Cameroon (featuring key development locations such as **Nkake** and **Massoumbou**). Built using Next.js, React, Tailwind CSS, and Supabase, the project delivers a responsive, performant user experience for land acquisition, project showcases, automated receipt generation, and backend business logic.

---

## 🛠️ Tech Stack & Architecture

- **Framework:** [Next.js](https://nextjs.org/) (App Router)
- **Language:** TypeScript
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **Backend / Database:** [Supabase](https://supabase.com/) (PostgreSQL & Authentication)
- **Icons & Assets:** Lucide React / Custom Public Assets
- **Development Environment:** GitHub Codespaces / VS Code

---

## 📁 Repository Structure

```text
├── app/
│   ├── page.tsx          # Homepage / Hero section with Vision-H branding
│   ├── layout.tsx        # Global layout configuration
│   └── ...              # Sub-routes and API endpoints
├── public/
│   ├── vision-h-logo-full.png  # Primary Vision-H brand logo
│   └── ...              # Property imagery and static assets
├── lib/
│   └── supabase/        # Supabase client configuration and helpers
├── components/          # Reusable UI components
├── package.json
└── tsconfig.json
### 🚀 Getting Started

#### Option A: Open in GitHub Codespaces (Recommended)

1. Launch this repository directly in **GitHub Codespaces**.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Set up environment variables (see below).
4. Verify TypeScript compilation:
   ```bash
   npx tsc --noEmit
   ```
5. Run the development server:
   ```bash
   npm run dev
   ```

---

#### Option B: Local Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/nkangha-sunny-junior/real-estate.git
   cd real-estate
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure Environment Variables:**
   Create a `.env.local` file in the root directory:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. **Verify TypeScript Compilation:**
   ```bash
   npx tsc --noEmit
   ```

5. **Run the Development Server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser to view the application.

---

### 🔧 Workflows & Codespaces Tips

- **TypeScript Verification:** Run `npx tsc --noEmit` before committing code to ensure clean builds.
- **Static Assets:** Place all logo variations and property media in the `/public` directory. Ensure asset paths match EXACTLY (e.g., `/public/vision-h-logo-full.png`).

---

### 📄 License

This project is proprietary and built for **Vision-H — Foncier et Investissement (Douala)**. All rights reserved.
