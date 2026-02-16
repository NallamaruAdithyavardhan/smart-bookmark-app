This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

## Smart Bookmark App

A full-stack Smart Bookmark Manager built with Next.js (App Router) and Supabase featuring secure Google OAuth authentication, Row Level Security (RLS), and real-time multi-tab synchronization.

## Live Demo:
https://smart-bookmark-app-ruddy-six.vercel.app

## Tech Stack

Frontend: Next.js 16 (App Router), React, Tailwind CSS

Backend: Supabase (PostgreSQL)

Authentication: Google OAuth (via Supabase Auth)

Security: Row Level Security (RLS)

Realtime: Supabase Realtime subscriptions

Deployment: Vercel

## Features
 Google Authentication

Login using Google OAuth

Secure session handling

Production-ready OAuth configuration

## Private Bookmarks (RLS)

Each user can only see their own bookmarks

Enforced using Supabase Row Level Security policies

## Real-Time Updates

Multi-tab synchronization

Changes reflect instantly without page refresh

Uses Supabase postgres_changes subscription

## Bookmark Management

Add bookmarks (Title + URL)

Delete bookmarks

Sorted by latest created

## 🏗 Architecture Overview
Frontend (Next.js)
        ↓
Supabase Auth (Google OAuth)
        ↓
Supabase PostgreSQL
        ↓
Row Level Security Policies
        ↓
Realtime Subscriptions

## 🛠 Database Schema
create table bookmarks (
  id uuid primary key,
  user_id uuid references auth.users not null,
  url text not null,
  title text not null,
  created_at timestamp default now()
);

## 🔐 RLS Policy
create policy "Users can manage their own bookmarks"
on bookmarks
for all
using (auth.uid() = user_id)
with check (auth.uid() = user_id);


This ensures users can only access their own data.

## ⚠️ Challenges Faced
## 1️⃣ OAuth Redirect Issues

Production domain needed to be added in:

Supabase URL Configuration

Google Cloud OAuth settings

Resolved by correctly configuring:

Authorized JavaScript Origins

Callback URLs

## 2️⃣ Row Level Security Setup

Incorrect policies initially blocked inserts.

Solved by:

Enabling RLS

Adding proper auth.uid() check

## 3️⃣ Realtime Subscription Cleanup

Prevented memory leaks by:

Removing channels on component unmount

Using supabase.removeChannel()

## 🧪 Testing
Multi-Tab Realtime Test

Open dashboard in two tabs

Add bookmark in tab 1

Automatically appears in tab 2

✔ Verified working.

## 📦 Installation (Local Setup)
git clone https://github.com/YOUR_USERNAME/smart-bookmark-app.git
cd smart-bookmark-app
npm install


## Create .env.local:

NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_publishable_key


Run:

npm run dev

## 🎯 What Makes This Project Strong

Clean folder structure

Production-ready OAuth

Proper RLS security

Real-time multi-tab sync

No console errors

Fully deployed on Vercel

## 📬 Author

Adithyavardhan Nallamaru
Fullstack Developer | ML Enthusiast

## 🚀 Submission Ready

This project demonstrates:

Authentication

Authorization

Realtime systems

Secure database design

Production deployment
