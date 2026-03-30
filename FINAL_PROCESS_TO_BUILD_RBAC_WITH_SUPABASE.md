# Pro RBAC Architecture: Supabase + Next.js Setup Guide

This document outlines the step-by-step process to replicate the Role-Based Access Control (RBAC) architecture used in this starter kit. 

By default, Supabase uses `user_metadata` for roles, which is vulnerable to client-side manipulation. This architecture abandons that in favor of a secure, Postgres-backed `user_roles` table, automated database triggers, and Row Level Security (RLS).

## Phase 1: The Database Blueprint (SQL)

Run this script in the Supabase **SQL Editor** to instantly build the database architecture, security policies, and automation triggers.

```sql
-- 1. Create the Role Types (Enum)
CREATE TYPE public.app_role AS ENUM ('superadmin', 'admin', 'member');

-- 2. Create the Roles Table
CREATE TABLE public.user_roles (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE NOT NULL UNIQUE,
  role app_role DEFAULT 'member'::app_role NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now() NOT NULL
);

-- 3. Turn on the RLS Firewall
ALTER TABLE public.user_roles ENABLE ROW LEVEL SECURITY;

-- 4. Create the Policy: Users can only read their own role 
-- (Next.js uses this to route the UI securely)
CREATE POLICY "Users can read own role" ON public.user_roles
  FOR SELECT USING (auth.uid() = user_id);

-- 5. Create the Automation Script (The Tripwire)
CREATE OR REPLACE FUNCTION public.handle_new_user() 
RETURNS trigger AS $$
BEGIN
  INSERT INTO public.user_roles (user_id, role)
  VALUES (new.id, 'member');
  RETURN new;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- 6. Attach the Tripwire to the Auth System
CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();
```

---

## Phase 2: Supabase Auth Configuration (For Local Dev)

To enable rapid testing without email verification hurdles, adjust the following in the Supabase Dashboard:

1. Go to **Authentication** -> **Providers** -> **Email**.
2. Toggle **Confirm email** to `OFF`.
3. Toggle **Secure email change** to `OFF`.
4. Go to **Authentication** -> **Advanced**.
5. Change **Minimum Password Length** to `1` (or your preferred dev standard).

---

## Phase 3: Environment Variables

Your Next.js app requires three specific keys to execute the "One-Two Punch" (creating Admins securely via the backend). 

Add these to your `.env.local`:

```env
# Standard Public Keys (For the Next.js Receptionist)
NEXT_PUBLIC_SUPABASE_URL=your_project_url
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_anon_key

# The Master Key (CRITICAL: Never expose to the browser)
# Used exclusively on the server to bypass RLS and elevate standard members to Admins
SUPABASE_SECRET_KEY=your_service_role_key
```

---

## Phase 4: Minting the "Genesis User" (First Superadmin)

Because the system is perfectly locked down, the app cannot natively create a Superadmin. The first master account must be created manually.

1. **Register:** Sign up for an account via your Next.js frontend (e.g., `boss@email.com`). The database trigger will automatically assign this user the `member` role.
2. **Access the Vault:** Go to the Supabase Web Dashboard -> **Table Editor** -> `user_roles`.
3. **Elevate:** Find your user's row, double-click the `member` text, change it to `superadmin`, and save.
4. **Log In:** Log back into the Next.js app. The system will recognize the new database role and route you to the Superadmin portal.

From this point forward, all standard `member` accounts are handled automatically by the database, and `admin` accounts are generated via the protected Superadmin UI using the `SUPABASE_SECRET_KEY`.
