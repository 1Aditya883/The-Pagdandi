# The Pagdandi (User Interface)

**Pagdandi** is a responsive, secure, and theme-consistent user-facing web application built as part of a **final-year client project**. This repository contains only the **UI side** of the application. The admin dashboard is maintained separately.

> 🎓 **Project Type:** Final-year client project (BCA)  
> 🎯 **Scope (this repo):** Public-facing UI: home, about, contact, login, signup, blog, poets  
> 🛠️ **Admin panel:** Developed and maintained in a separate repository

## Features

- Custom theme and UI per client branding
- Google OAuth authentication
- Contact form with validation
- Paginated blog listing
- Blogs created by authenticated users
- Latest blogs displayed on the home page
- Static poets section

## Pages

- `/` - Home
- `/about` - About
- `/contact` - Contact form
- `/login` - Login (Google OAuth)
- `/signup` - Signup
- `/blogs` - Paginated blogs
- `/poets` - Static poets section

## Tech stack

- Next.js (App Router)
- Tailwind CSS
- TypeScript
- React Hook Form
- NextAuth
- React Toast Notifications

## Getting started

Clone the repository and install dependencies:

```bash
git clone https://github.com/1Aditya883/The-Pagdandi.git
cd The-Pagdandi
npm install
```

Create a `.env.local` file and configure the authentication environment variables required by the project. Use your own credentials and do not commit secrets:

```env
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=replace_with_a_local_secret
GOOGLE_CLIENT_ID=replace_with_your_google_client_id
GOOGLE_CLIENT_SECRET=replace_with_your_google_client_secret
```

Start the development server:

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

This repository contains the user-facing UI. The admin dashboard and any separately hosted backend services are maintained outside this repository.
