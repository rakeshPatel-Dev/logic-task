# User & Posts Dashboard - Vrit Technology Trainee Task

A high-performance, premium-designed dashboard built with **Next.js 15 (App Router)** and **TypeScript**. This project implements "Task 2 (Logical)" of the Vrit Technology Frontend Trainee assignment, featuring a minimalist B&W SaaS aesthetic.

## 🚀 Live Demo
*(Insert your live URL here after deployment, e.g., on Vercel)*

## ✨ Key Features

- **User Directory**: Centralized management of users with real-time, client-side filtering.
- **Instant Search**: Optimized search logic to filter users by Name and Email simultaneously.
- **Dynamic Post Management**: View all posts for a specific user via dynamic routing.
- **Add New Post**: Functional form with **Zod validation** for title and body.
- **Persistence**: Newly created posts are stored in `localStorage` and persist across browser sessions.
- **B&W SaaS Aesthetic**: A neutral, monochromatic, and professional design system powered by **Tailwind CSS**.
- **Responsive Layout**: Designed for seamless use across mobile, tablet, and desktop devices.
- **State Management**: Centralized store using **Zustand** for predictable data flow and local storage sync.

## 🛠️ Tech Stack

- **Framework**: [Next.js 15](https://nextjs.org/) (App Router)
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **State Management**: [Zustand](https://zustand-demo.pmnd.rs/)
- **Form Validation**: [Zod](https://zod.dev/) & [React Hook Form](https://react-hook-form.com/)
- **Icons**: [Lucide React](https://lucide.dev/)

## 📦 Getting Started

### Prerequisites

- Node.js (Latest LTS version recommended)
- npm or yarn

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```

2. Navigate to the project directory:
   ```bash
   cd user-dashboard
   ```

3. Install dependencies:
   ```bash
   npm install
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## 📁 Folder Structure

```text
src/
├── app/            # Next.js App Router (Pages & Layouts)
├── components/     # Reusable UI components (Cards, Forms, Lists)
├── store/          # Zustand state management stores
├── lib/            # Utility functions and validation schemas
├── types/          # TypeScript interfaces and types
└── app/globals.css # Global styles and theme tokens
```

## 📝 Assignment Requirements (Task 2)

- [x] Fetch users and posts from JSONPlaceholder API.
- [x] Implement "View Posts" navigation to `/users/[id]`.
- [x] Instant client-side search filtering.
- [x] Integrated Loading/Error states.
- [x] Local storage persistence for new posts.
- [x] **Bonus**: Zustand state management.
- [x] **Bonus**: Zod form validation.
- [x] **Bonus**: Next.js App Router features.

---
Developed as part of the **Vrit Technology** Recruitment Process.
