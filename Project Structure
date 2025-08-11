Let me analyze the project structure by examining the key files to understand how this Digital 60 training platform is organized.

Based on my analysis of the project files, I can now provide you with a comprehensive overview of the **Digital 60** project structure:

## Project Overview

**Digital 60** is a React-based web application for a 60-day digital training bootcamp. It's a comprehensive learning platform that tracks student progress through weekly modules covering digital marketing, entrepreneurship, web3, and more.

## High-Level Architecture

graph TD
    A[main.tsx] --> B[App.tsx]
    B --> C[BrowserRouter + Routes]
    B --> D[AuthProvider]
    B --> E[QueryClientProvider]

    C --> F[Page Components]
    F --> G[Index - Landing/Dashboard]
    F --> H[Auth - Login/Register]
    F --> I[Quiz - Weekly Quizzes]
    F --> J[Leaderboard - User Rankings]
    F --> K[Other Pages]

    D --> L[AuthContext]
    L --> M[Supabase Auth]

    G --> N[Components]
    N --> O[DayCalendar - 7 weeks, 35 days]
    N --> P[WeeklyQuiz - Assessment system]
    N --> Q[UserProgress - Track completion]
    N --> R[UI Components]

    M --> S[Database Tables]
    S --> T[user_progress]
    S --> U[quiz_results]
    S --> V[profiles]
    S --> W[leaderboard]

## Core Structure Breakdown

### **1. Entry Point & Routing**
- **`src/main.tsx`**: Application entry point
- **`src/App.tsx`**: Main router with 10+ pages including Index, Auth, Quiz, Leaderboard, etc.

### **2. Authentication System**
- **`src/contexts/AuthContext.tsx`**: Manages user authentication state with Supabase
- **`src/pages/Auth.tsx`**: Login/registration page
- **`src/utils/authSecurity.ts`**: Security utilities for input validation and auth cleanup

### **3. Core Learning Platform**

#### **Calendar System** (`src/components/DayCalendar.tsx`)
- **7 weeks, 35 days total** covering different digital topics:
  - Week 1: Digital fundamentals & opportunities in Africa
  - Week 2: Personal branding & LinkedIn optimization  
  - Week 3: Google ecosystem (SEO, Ads, Analytics)
  - Week 4: Financial management for entrepreneurs
  - Week 5: Web development & UX design
  - Week 6: Freelancing & digital platforms
  - Week 7: Web3 & cryptocurrency concepts

#### **Quiz System** (`src/components/WeeklyQuiz.tsx`)
- Interactive assessments for weeks 3, 5, 6, and 7
- Questions stored in `src/components/quiz/sampleQuestions.ts`
- 60% passing score requirement
- Results saved to database with badges/achievements

#### **Progress Tracking** (`src/hooks/useUserProgress.ts`)
- Tracks completed days per user
- Syncs with Supabase database or localStorage fallback
- Real-time progress updates

### **4. Database Schema** (Supabase)
Key tables from `src/integrations/supabase/types.ts`:

- **`user_progress`**: Tracks completed days per user
- **`quiz_results`**: Stores quiz scores and pass/fail status
- **`profiles`**: User profiles with country information
- **`leaderboard`**: Rankings based on progress and quiz scores
- **`gratitude_messages`**: Community wall of gratitude

### **5. Component Architecture**

#### **Pages** (`src/pages/`)
- **Index**: Main dashboard with calendar, progress tracking, and community features
- **Quiz**: Standalone quiz interface
- **Leaderboard**: User rankings and achievements
- **About/Contact/Speakers**: Static informational pages

#### **Shared Components** (`src/components/`)
- **Header/Footer**: Navigation and branding
- **UserDashboard**: Progress visualization with badges
- **ParticipantMap**: Global community visualization
- **CountrySelector**: User location selection

#### **UI System** (`src/components/ui/`)
- Complete design system using Radix UI + Tailwind CSS
- Reusable components (Button, Card, Dialog, etc.)

### **6. Key Features**

1. **Gamification**: 
   - Day completion tracking
   - Weekly quizzes with passing requirements
   - Badge system for achievements
   - Leaderboard competition

2. **Community**:
   - Global participant map
   - Wall of gratitude messages
   - Country-based community insights

3. **Security**:
   - Input validation and sanitization
   - Rate limiting
   - Secure authentication flows

4. **Progressive Learning**:
   - Sequential unlocking (certain days trigger quizzes)
   - Content organized by professional development themes
   - Practical exercises and case studies

### **7. Technology Stack**
- **Frontend**: React 18 + TypeScript + Vite
- **Styling**: Tailwind CSS + Radix UI components
- **Backend**: Supabase (auth, database, real-time)
- **State Management**: React Query + Context API
- **Routing**: React Router v6

The project follows modern React patterns with a strong emphasis on user experience, gamification, and community building around digital skills education for African markets.

Based on my analysis, I can see that this is a well-structured learning management system. The main areas that could be enhanced are:

1. **Week 7 Quiz Integration**: Currently Week 7 (Web3) has quiz questions but no trigger mechanism like the other weeks
2. **Content Management**: The daily topics are hardcoded and could benefit from a more flexible content system
3. **Advanced Progress Analytics**: More detailed tracking of learning patterns and engagement
4. **Mobile Optimization**: Enhanced mobile experience for the calendar and quiz interfaces
5. **Content Delivery**: Integration of actual lesson content beyond just topic titles

The current implementation provides a solid foundation for tracking progress through a structured 35-day digital skills bootcamp with gamification elements and community features.
