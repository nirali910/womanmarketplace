# Brahm Women Marketplace

A complete marketplace platform for women entrepreneurs with integrated **Udemy/Coursera-grade LMS** built with Next.js 15, React 19, TypeScript, Supabase, and Tailwind CSS v4.

## 🚀 Features

### 🛍️ **Marketplace Core**
- **Seller onboarding** - Registration, verification, profile management
- **Product listings** - CRUD, categories, search, filters, image uploads
- **Direct WhatsApp enquiries** - Buyer-seller communication
- **Seller profiles** - Public business pages at `/business/[slug]`
- **Reviews & ratings** - Trust system with verification badges
- **Sponsored listings** - Promotional opportunities
- **Analytics dashboard** - Sales, views, enquiries tracking

### 🎓 **Learning Management System (LMS)** - *Udemy/Coursera Grade*
- **Course Builder** - Drag-drop curriculum builder for instructors
- **Video Streaming** - HLS/DASH support (Mux, Vimeo, AWS IVS)
- **Multi-format Lessons** - Video, Text, Quiz, Assignment, Download, Live
- **Quiz Engine** - 5 question types (single/multiple choice, true/false, short answer, essay) with auto-grading
- **Assignments** - Rubric-based grading, file submissions
- **Progress Tracking** - Video watch time, lesson completion, course progress
- **Certificates** - Auto-issuance on completion, verification codes
- **Learning Paths** - Course bundles with sequential enrollment
- **Discussions** - Course Q&A with voting
- **Private Notes** - Student note-taking per lesson
- **Instructor Analytics** - Revenue, enrollment, completion, engagement metrics

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | Next.js 15 (App Router) |
| Language | TypeScript 5 |
| UI | React 19, Tailwind CSS v4 |
| Database | Supabase (PostgreSQL) |
| Auth | Supabase Auth (Email, OAuth) |
| Storage | Supabase Storage |
| Video | Mux / Vimeo / AWS IVS (configurable) |
| Icons | Lucide React |
| Forms | React Hook Form + Zod |

## 📁 Project Structure

```
src/
├── app/                    # Next.js App Router pages
│   ├── api/               # API routes
│   │   └── lms/           # LMS API endpoints
│   ├── dashboard/         # Seller dashboard
│   ├── instructor/        # Instructor course builder
│   ├── learn/             # Student learning portal
│   └── business/[slug]/   # Public seller profiles
├── components/
│   ├── lms/               # LMS components (CourseBuilder, CoursePlayer, QuizPlayer)
│   └── ui/                # Reusable UI components
├── lib/
│   ├── lms-queries.ts     # 80+ LMS database queries
│   ├── queries.ts         # Marketplace queries
│   ├── auth.ts            # Auth helpers
│   └── utils.ts           # Utilities
└── supabase/
    └── migrations/        # Database migrations
```

## 🗄️ Database Schema (LMS Extension)

15 new tables:
- `course_modules` - Course sections/chapters
- `lessons` - Individual lessons (6 types)
- `quizzes` - Quiz containers
- `quiz_questions` - 5 question types
- `quiz_attempts` - Student attempts with auto-grading
- `assignments` - Assignment definitions
- `assignment_submissions` - Student submissions
- `lesson_progress` - Video watch time, completion
- `certificates` - Issued certificates with verification
- `learning_paths` - Course bundles
- `learning_path_enrollments` - Path enrollments
- `discussions` - Course discussions
- `discussion_replies` - Threaded replies
- `discussion_votes` - Up/down votes
- `notes` - Private student notes

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- Supabase account
- Video provider (Mux/Vimeo/AWS IVS) - optional for development

### Installation

```bash
# Clone and install
cd women-marketplace
npm install

# Set up environment variables
cp .env.example .env.local
# Edit .env.local with your Supabase credentials

# Run database migration in Supabase Dashboard SQL Editor
# File: supabase/migrations/01_lms_extension.sql

# Create storage buckets in Supabase Dashboard:
# lesson-videos, lesson-materials, assignment-submissions, 
# certificate-pdfs, certificate-templates, quiz-media

# Start development server
npm run dev
```

Visit `http://localhost:3000`

## 📦 Key Pages

| Page | URL | Access |
|------|-----|--------|
| Home | `/` | Public |
| Categories | `/categories` | Public |
| Search | `/search` | Public |
| Seller Profile | `/business/[slug]` | Public |
| Dashboard | `/dashboard` | Seller |
| Course Builder | `/instructor/course-builder/[skillId]` | Instructor |
| Course Landing | `/learn/[skillId]` | Enrolled/Preview |
| Lesson Player | `/learn/[skillId]/[lessonId]` | Enrolled |
| Quiz Player | `/learn/[skillId]/quiz/[quizId]` | Enrolled |

## 🔧 Environment Variables

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# Video Provider (choose one)
MUX_TOKEN_ID=xxx
MUX_TOKEN_SECRET=xxx
# OR
VIMEO_ACCESS_TOKEN=xxx
# OR
AWS_IVS_CHANNEL_ARN=xxx
```

## 📝 Scripts

```bash
npm run dev          # Development server
npm run build        # Production build
npm run start        # Preview production build
npm run lint         # ESLint + TypeScript check
npm run seed         # Seed database (optional)
```

## 🔐 Role-Based Access

| Role | Capabilities |
|------|-------------|
| `customer` | Browse, purchase, learn |
| `seller` | All customer + manage products, skills, enquiries |
| `instructor` | All seller + course builder, analytics |
| `admin` | Full access + admin panel |

## 📄 License

MIT License - Built for women entrepreneurs empowerment.