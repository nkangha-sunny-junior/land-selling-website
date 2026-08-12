# Vision-H — Real Estate & Investment Platform (Douala)

Vision-H is a modern real estate platform tailored for land sales and investment opportunities in Douala, Cameroon (featuring key locations such as Nkake and Massoumbou). Built using Next.js, React, Tailwind CSS, and Supabase, the project delivers a responsive, performant user experience for land acquisition and project showcases.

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
