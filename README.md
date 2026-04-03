# CULearn — Calcutta University Learning Platform

A structured, chronological video learning platform for Calcutta University students and teachers. Teachers create organised courses aligned to the CU syllabus; students track progress subject by subject.

---

## Features

**For teachers**
- Create courses tagged by department, programme, and semester
- Organise content into subjects in the correct chronological order
- Upload videos directly (stored on Cloudflare R2)
- Publish / unpublish courses at any time

**For students**
- Browse and enroll in courses
- Watch videos in the correct order
- Automatic progress tracking (marks watched at 90% completion)
- Resume from where you left off
- Per-subject and overall progress dashboard

---

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router) |
| Styling | Tailwind CSS |
| Auth | NextAuth.js (credentials + JWT) |
| Database | PostgreSQL via Prisma ORM |
| Video storage | Cloudflare R2 |
| Deployment | Vercel |

---

## Local setup

### 1. Clone and install

```bash
git clone <your-repo>
cd culearn
npm install
```

### 2. Set up environment variables

```bash
cp .env.example .env.local
```

Fill in `.env.local` with your credentials (see below for each service).

### 3. Set up the database (Neon — free tier)

1. Go to [neon.tech](https://neon.tech) and create a free account
2. Create a new project called `culearn`
3. Copy the **connection string** — it looks like:
   `postgresql://user:pass@host.neon.tech/culearn?sslmode=require`
4. Paste it as `DATABASE_URL` in `.env.local`

### 4. Set up Cloudflare R2 (video storage)

1. Go to [dash.cloudflare.com](https://dash.cloudflare.com) → **R2**
2. Create a bucket called `culearn-videos`
3. In bucket settings → enable **Public access** → copy the public URL
4. Go to **Manage R2 API tokens** → create a token with Read+Write access
5. Fill in `R2_ENDPOINT`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME`, `R2_PUBLIC_URL`

### 5. Push the database schema

```bash
npm run db:push
```

### 6. Seed demo data

```bash
npm run db:seed
```

This creates:
- Teacher: `schakraborty@culearn.in` / `teacher123`
- Student: `arjun.das@student.culearn.in` / `student123`
- A full Quantum Mechanics course with 8 lectures

### 7. Generate NextAuth secret

```bash
openssl rand -base64 32
```

Paste the output as `NEXTAUTH_SECRET` in `.env.local`.

### 8. Run the dev server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## Project structure

```
src/
├── app/
│   ├── api/               # All API routes
│   │   ├── auth/          # Login, register, NextAuth
│   │   ├── courses/       # Course CRUD
│   │   ├── videos/        # Video upload (presigned R2 URLs)
│   │   ├── progress/      # Watch progress tracking
│   │   └── enroll/        # Student enrollment
│   ├── auth/              # Login + register pages
│   ├── student/           # Student dashboard, courses, watch, progress
│   └── teacher/           # Teacher dashboard, course builder
├── components/
│   ├── layout/            # Navbar, AuthProvider
│   ├── student/           # EnrollButton, VideoPlayer
│   ├── teacher/           # CourseEditor (full course builder)
│   └── ui/                # ProgressBar, Toaster
├── lib/
│   ├── auth.ts            # NextAuth config
│   ├── prisma.ts          # Prisma singleton
│   ├── r2.ts              # Cloudflare R2 client
│   └── utils.ts           # Helpers, constants
└── types/
    └── index.ts           # TypeScript types
prisma/
├── schema.prisma          # Full data model
└── seed.ts                # Demo data
```

---

## Deployment to Vercel

1. Push to GitHub
2. Import project at [vercel.com](https://vercel.com)
3. Add all environment variables from `.env.local` in the Vercel dashboard
4. Set `NEXTAUTH_URL` to your production URL (e.g. `https://culearn.vercel.app`)
5. Deploy — Vercel auto-runs build and handles everything

---

## Database model

```
User (teacher / student)
 └── Course (department, programme, semester)
      └── Subject (ordered)
           └── Video (ordered, stored in R2)
                └── VideoProgress (per student: watched, position)
Enrollment (student ↔ course)
```

---

## Next features to build

- [ ] Teacher analytics — who watched what, completion rates
- [ ] Comments / Q&A per video
- [ ] PDF notes upload per subject
- [ ] Mobile-responsive improvements
- [ ] Email notifications on new course publish
- [ ] Admin panel for college-level management
