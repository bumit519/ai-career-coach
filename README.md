# 🚀 AI Career Coach
### AI-Powered Career Growth & Intelligence Platform

[![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)
[![Neon Database](https://img.shields.io/badge/Neon-PostgreSQL-00E599?style=for-the-badge&logo=postgresql&logoColor=black)](https://neon.tech/)
[![Google Gemini](https://img.shields.io/badge/Google_Gemini-AI-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![Clerk](https://img.shields.io/badge/Clerk-Auth-6C47FF?style=for-the-badge&logo=clerk&logoColor=white)](https://clerk.com/)
[![Inngest](https://img.shields.io/badge/Inngest-Workflows-FF5A54?style=for-the-badge&logo=inngest&logoColor=white)](https://www.inngest.com/)

---

## 📖 Overview

**AI Career Coach** is a comprehensive, production-ready SaaS platform engineered to help job seekers, professionals, and students supercharge their career trajectory. Leveraging state-of-the-art **Google Gemini AI**, **Server Actions**, **Prisma ORM**, and **Inngest Workflow Orchestration**, the platform delivers intelligent, contextual career guidance tailored to each individual's industry, skills, and aspirations.

---

## ✨ Key Features

### 🧠 1. AI Resume Builder
- **ATS-Optimized Resumes:** Generates tailored, keyword-rich resume content compliant with Applicant Tracking Systems.
- **Dynamic Role Alignment:** Adapts experience points, summaries, and skill highlights to match specific target job descriptions.
- **Markdown & PDF Ready:** Live preview and formatted export for immediate applications.

### ✍️ 2. AI Cover Letter Generator
- **Personalized Company Pitch:** Crafts compelling, company-specific cover letters within seconds.
- **Tone & Impact Alignment:** Highlights relevant achievements and aligns candidate strengths with company culture.
- **Customizable Drafts:** Full rich-text markdown editor support for fine-tuning.

### 🎯 3. AI Interview Preparation & Quizzes
- **Role-Specific Mock Assessments:** Generates domain-focused technical and behavioral interview questions.
- **Instant Scoring & Detailed Feedback:** Analyzes answers in real-time, providing constructive improvements and model answers.
- **Progress Tracking:** Monitors performance history and identifies knowledge gaps.

### 📊 4. Real-Time Industry & Career Insights
- **Market Trends & Growth Areas:** Live industry analysis powered by Gemini AI.
- **Skill Demand & Salary Intelligence:** Data-driven insights into high-value skills and compensation ranges.
- **Next-Step Recommendations:** Strategic suggestions to stay competitive in evolving markets.

### 🔐 5. Robust Authentication & User Isolation
- **Clerk Authentication:** Seamless multi-provider sign-in, session management, and route protection.
- **Tailored Onboarding:** User profiling to ensure AI responses match industry domain and experience level.

### ⚙️ 6. Event-Driven AI Workflows
- **Inngest Background Processing:** Asynchronous, non-blocking AI generation and cron-based market trend synchronizations.
- **Fault-Tolerant Retries:** Resilient background execution for seamless user experience.

---

## 🛠️ Tech Stack & Architecture

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend Framework** | [Next.js 15 (App Router)](https://nextjs.org/) | Server-side rendering, React Server Components, routing |
| **UI & Styling** | [Tailwind CSS](https://tailwindcss.com/) + [shadcn/ui](https://ui.shadcn.com/) | Responsive, modern dark-mode aesthetic design system |
| **AI Engine** | [Google Gemini 2.5 / Flash](https://ai.google.dev/) | Generative AI models for resumes, insights, and interview evaluation |
| **Database & ORM** | [Neon PostgreSQL](https://neon.tech/) + [Prisma ORM](https://www.prisma.io/) | Serverless scalable database & type-safe data access |
| **Authentication** | [Clerk Auth](https://clerk.com/) | Secure authentication, onboarding flows, and user management |
| **Workflow Engine** | [Inngest](https://www.inngest.com/) | Asynchronous background jobs and AI workflow orchestration |
| **Form Handling** | [React Hook Form](https://react-hook-form.com/) + [Zod](https://zod.dev/) | Client & server schema validation |

---

## ⚡ Quick Start & Local Setup

Follow these steps to set up the project locally on your machine.

### 1. Prerequisites
- **Node.js**: v18.18.0 or higher
- **npm** / **yarn** / **pnpm**
- **Neon PostgreSQL** account (or any Postgres instance)
- **Clerk** account for authentication keys
- **Google AI Studio** account for Gemini API Key

### 2. Clone the Repository
```bash
git clone https://github.com/<your-username>/ai-career-coach.git
cd ai-career-coach
```

### 3. Install Dependencies
```bash
npm install
```

### 4. Configure Environment Variables
Create a `.env` file in the root directory and add the following keys:

```env
# Database (Neon PostgreSQL)
DATABASE_URL="postgresql://<user>:<password>@<host>/<dbname>?sslmode=require"

# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...

NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/onboarding
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/onboarding

# Google Gemini AI
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-2.5-flash
```

### 5. Run Database Migrations
Generate Prisma client and push schema migrations to your database:

```bash
npx prisma generate
npx prisma db push
```

### 6. Start the Development Server
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to view the application.

---

## 📁 Project Structure

```bash
ai-career-coach/
├── actions/             # Next.js Server Actions (AI generation, user, resume, interview)
│   ├── cover-letter.js  # Cover letter creation and management
│   ├── dashboard.js     # Industry insights and analytics
│   ├── interview.js     # Quiz generation and evaluation
│   ├── resume.js        # ATS resume builder actions
│   └── user.js          # User onboarding and profile state
├── app/                 # Next.js 15 App Router pages & API routes
│   ├── (auth)/          # Authentication routes (Sign In / Sign Up)
│   ├── (main)/          # Core SaaS application routes (Dashboard, Resume, Interview)
│   ├── api/inngest/     # Inngest webhook route handlers
│   ├── globals.css      # Design system tokens and global styles
│   ├── layout.js        # Root layout with theme and Clerk providers
│   └── page.js          # Modern landing page
├── components/          # Reusable UI components & shadcn primitives
│   ├── ui/              # Radix UI + shadcn styled primitives
│   ├── header.jsx       # Navigation bar with user status
│   └── hero.jsx         # Hero section with dynamic animations
├── data/                # Static datasets (features, industries, FAQs)
├── lib/                 # Utility libraries, Inngest client, and Prisma singleton
│   ├── checkUser.js     # User verification helper
│   ├── inngest/         # Inngest client and background workflow definitions
│   └── prisma.js        # Database connection pool manager
├── prisma/              # Prisma schema definitions
│   └── schema.prisma    # PostgreSQL data models
└── public/              # Static assets, logos, and media
```

---

## 🎯 Engineering & Architectural Highlights

- **Server Actions & React Server Components:** Minimizes client-side JavaScript bundle size while enabling seamless data mutations.
- **Robust Database Connection Management:** Configured with connection pooling for serverless environments (Neon DB).
- **Graceful Rate-Limit & Error Handling:** Built-in safeguards around AI calls to ensure uptime and responsiveness.
- **Modern Design System:** Dark-mode first UI using glassmorphic cards, gradients, and micro-interactions.

---

## 👨‍💻 Author

**Sumit Chauhan**  
*Full Stack Developer & AI Engineer*  

- **GitHub:** [@bumit519](https://github.com/bumit519)  
- **Email:** [snchauhan519@gmail.com](mailto:snchauhan519@gmail.com)

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.
