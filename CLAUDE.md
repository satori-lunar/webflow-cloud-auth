# CLAUDE.md - AI Assistant Guide

This document provides comprehensive guidance for AI assistants working with this codebase.

## Project Overview

This is a **Next.js 15.2.5** boilerplate application with **Memberstack authentication**, designed for deployment on **Webflow Cloud**. The project provides a complete authentication system (login, signup, password reset, protected routes) with a modern UI built using shadcn/ui components.

**Key Features:**
- Complete Memberstack authentication flow
- Protected routes with auth guards
- Password reset functionality
- Social login (Google)
- Account management interface
- Modern dashboard with data visualization
- Fully responsive UI

## Tech Stack

### Core Framework
- **Next.js 15.2.5** - React framework with App Router
- **React 19** - UI library
- **TypeScript 5** - Type safety

### Styling & UI
- **Tailwind CSS 4** - Utility-first CSS framework
- **shadcn/ui** - Component library (New York style)
- **Radix UI** - Unstyled accessible components
- **Lucide React** - Icon library
- **next-themes** - Dark mode support

### Authentication
- **@memberstack/dom 2.0.1** - Authentication provider

### Data Visualization
- **Recharts** - Charts and data visualization
- **@tanstack/react-table** - Table components

### Deployment
- **Webflow Cloud** - Primary deployment target
- **@opennextjs/cloudflare** - Cloudflare Workers adapter
- **Cloudflare Workers** - Edge runtime support

## Project Structure

```
/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── account/           # Account management page
│   │   ├── dashboard/         # Main dashboard (protected)
│   │   ├── login/             # Login page
│   │   ├── signup/            # Signup page
│   │   ├── forgot-password/   # Forgot password page
│   │   ├── reset-password/    # Reset password page
│   │   ├── layout.tsx         # Root layout with AuthGuard
│   │   ├── page.tsx           # Root page (redirects)
│   │   └── globals.css        # Global styles
│   ├── components/
│   │   ├── ui/                # shadcn/ui components
│   │   ├── auth-guard.tsx     # Authentication wrapper
│   │   ├── login-form.tsx     # Login form component
│   │   ├── signup-form.tsx    # Signup form component
│   │   ├── forgot-password-form.tsx
│   │   ├── reset-password-form.tsx
│   │   ├── app-sidebar.tsx    # Application sidebar
│   │   ├── site-header.tsx    # Page headers
│   │   ├── nav-*.tsx          # Navigation components
│   │   └── *.tsx              # Feature components
│   ├── lib/
│   │   ├── memberstack.ts     # Memberstack initialization
│   │   └── utils.ts           # Utility functions (cn)
│   ├── hooks/
│   │   └── use-mobile.ts      # Mobile detection hook
│   └── devlink/               # Webflow Devlink types
├── public/                     # Static assets
├── .env.example               # Environment variable template
└── [config files]             # Various configuration files
```

## Key Conventions

### Import Aliases
The project uses path aliases defined in `tsconfig.json`:
- `@/*` → `./src/*`

**Example:**
```typescript
import { getMemberstack } from "@/lib/memberstack"
import { Button } from "@/components/ui/button"
```

### File Naming
- **Pages:** `page.tsx` (Next.js convention)
- **Layouts:** `layout.tsx` (Next.js convention)
- **Components:** `kebab-case.tsx` (e.g., `auth-guard.tsx`, `login-form.tsx`)
- **Utilities:** `kebab-case.ts` (e.g., `memberstack.ts`, `utils.ts`)

### Component Patterns
- Use `"use client"` directive for client-side components (forms, auth, hooks)
- Server components by default (pages that don't need client interactivity)
- Extract forms into separate components (e.g., `login-form.tsx`)
- Use TypeScript interfaces for props

## Authentication System

### Memberstack Integration

The authentication system is centralized in `/src/lib/memberstack.ts`:

```typescript
// Dynamic import prevents SSR issues
export async function getMemberstack() {
  if (typeof window === "undefined") {
    throw new Error("Memberstack can only be used on the client side")
  }

  if (!memberstackInstance) {
    const memberstackDOM = (await import("@memberstack/dom")).default
    memberstackInstance = memberstackDOM.init({
      publicKey: process.env.NEXT_PUBLIC_MEMBERSTACK_PUBLIC_KEY!,
    })
  }

  return memberstackInstance
}
```

**Key Points:**
- Memberstack is client-side only (never use in server components)
- Use `getMemberstack()` helper function for consistent initialization
- Environment variable must be prefixed with `NEXT_PUBLIC_`

### Auth Guard Pattern

The `AuthGuard` component (`/src/components/auth-guard.tsx`) wraps the entire application in `/src/app/layout.tsx`:

**Public Routes:** `/login`, `/signup`, `/forgot-password`, `/reset-password`
**Protected Routes:** All others (requires authentication)

**Behavior:**
- Authenticated users on public routes → redirect to `/dashboard`
- Unauthenticated users on protected routes → redirect to `/login`
- Shows loading spinner while checking authentication state

### Authentication Flows

**Login:**
- Email/password: `memberstack.loginMemberEmailPassword({ email, password })`
- Google OAuth: `memberstack.loginWithProvider({ provider: "google" })`
- Success → redirect to `/dashboard`

**Signup:**
- `memberstack.signupMemberEmailPassword({ email, password, customFields })`
- Success → redirect to `/dashboard`

**Password Reset:**
1. Forgot password page: `memberstack.sendMemberResetPasswordEmail({ email })`
2. User clicks email link → redirect to `/reset-password?token=xxx`
3. Reset password page: `memberstack.resetMemberPassword({ token, newPassword })`

**Account Management:**
- Update profile: `memberstack.updateMember({ customFields: {...} })`
- Update email: `memberstack.updateMemberAuth({ email })`
- Change password: `memberstack.updateMemberAuth({ oldPassword, newPassword })`
- Get current user: `memberstack.getCurrentMember()`

## Component Patterns

### Form Components

All authentication forms follow this pattern:

```typescript
"use client"

export function LoginForm() {
  const [email, setEmail] = useState("")
  const [password, setPassword] = useState("")
  const [isLoading, setIsLoading] = useState(false)
  const [error, setError] = useState("")
  const router = useRouter()

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()
    setIsLoading(true)
    setError("")

    try {
      const memberstack = await getMemberstack()
      await memberstack.loginMemberEmailPassword({ email, password })
      router.push("/dashboard")
    } catch (err: any) {
      setError(err.message || "Failed to login")
    } finally {
      setIsLoading(false)
    }
  }

  return <form onSubmit={handleSubmit}>...</form>
}
```

**Pattern Elements:**
- Client component (`"use client"`)
- Controlled inputs with state
- Loading state to disable form during submission
- Error state for user feedback
- Try/catch with finally block
- Router navigation after success

### UI Components (shadcn/ui)

Located in `/src/components/ui/`. These are:
- Auto-generated by shadcn CLI
- Based on Radix UI primitives
- Styled with Tailwind CSS
- Should NOT be manually edited (regenerate if needed)

**Adding new UI components:**
```bash
npx shadcn add [component-name]
```

**Configuration:** `/components.json`
- Style: `new-york`
- Base color: `neutral`
- CSS variables: `true`
- Icon library: `lucide`

### Utility Function: `cn()`

Located in `/src/lib/utils.ts`, used for merging Tailwind classes:

```typescript
import { cn } from "@/lib/utils"

<div className={cn("base-class", conditional && "conditional-class", className)} />
```

## Routing Structure

### Base Path
**Important:** The application is mounted at `/app` (configured in `next.config.ts`)

```typescript
const nextConfig: NextConfig = {
  basePath: "/app",
}
```

**Implications:**
- All routes are prefixed with `/app`
- Local dev: `http://localhost:3000/app`
- Production: `https://your-site.webflow.io/app`
- Internal navigation uses relative paths (Next.js handles basePath)

### Route Organization

```
/app              → Root redirect
/app/login        → Login page (public)
/app/signup       → Signup page (public)
/app/forgot-password → Forgot password (public)
/app/reset-password  → Reset password (public, token required)
/app/dashboard    → Main dashboard (protected)
/app/account      → Account settings (protected)
```

## Styling and UI

### Tailwind Configuration

- **Config:** `tailwind.config.ts`
- **Global styles:** `src/app/globals.css`
- **Content paths:** `src/pages/**`, `src/components/**`, `src/app/**`

### CSS Variables
The project uses CSS custom properties for theming (defined in `globals.css`):
- `--background`, `--foreground`
- `--primary`, `--secondary`, `--accent`
- `--destructive`, `--muted`, `--border`
- Dark mode variants with `.dark` class

### Fonts
Defined in `src/app/layout.tsx`:
- **Inter** - Primary font (`--font-inter`)
- **Geist Sans** - Alternative sans (`--font-geist-sans`)
- **Geist Mono** - Monospace (`--font-geist-mono`)

### Responsive Design
- Mobile-first approach
- Use Tailwind responsive prefixes: `sm:`, `md:`, `lg:`, `xl:`
- Common breakpoints respected by shadcn components

## Environment Configuration

### Required Environment Variables

**File:** `.env` (create from `.env.example`)

```env
# Memberstack Configuration
NEXT_PUBLIC_MEMBERSTACK_PUBLIC_KEY="pk_sb_xxxxx"  # Public key (client-side)
MEMBERSTACK_SECRET_KEY="sk_sb_xxxxx"              # Secret key (server-side)
```

**Important:**
- `NEXT_PUBLIC_*` variables are exposed to the browser
- Non-prefixed variables are server-only
- Never commit `.env` to version control
- Update environment variables in Webflow Cloud dashboard for production

### Webflow Cloud Environment Setup

1. Go to Site Settings → Webflow Cloud
2. Navigate to Environment Variables tab
3. Add both keys:
   - `NEXT_PUBLIC_MEMBERSTACK_PUBLIC_KEY` (mark as visible)
   - `MEMBERSTACK_SECRET_KEY` (mark as secret)
4. Save and redeploy

## Development Workflow

### Local Development

```bash
# Install dependencies
npm install

# Run development server
npm run dev
# Opens at http://localhost:3000/app

# Build for production
npm run build

# Preview production build locally
npm run preview

# Type generation for Cloudflare
npm run cf-typegen

# Linting
npm run lint
```

### Git Workflow

**Main Branch:** `main` (or master)
**Feature Branches:** Use descriptive names

**Committing:**
1. Make changes
2. Test locally
3. Commit with clear messages
4. Push to GitHub

**Auto-deployment:** Pushing to the configured branch triggers automatic Webflow Cloud deployment

### Manual Deployment

```bash
npm run deploy
# Or: webflow cloud deploy
```

## Deployment

### Webflow Cloud Setup

The project is configured for Webflow Cloud deployment:

**Configuration files:**
- `webflow.json` - Webflow Cloud settings
- `next.config.ts` - basePath configuration
- `open-next.config.ts` - OpenNext adapter
- `wrangler.json` - Cloudflare Workers config

**Deployment Process:**
1. Connect GitHub repository in Webflow Cloud
2. Create environment (select branch, set mount path to `/app`)
3. Add environment variables
4. Publish Webflow site
5. Push to GitHub or run `npm run deploy`

### Cloudflare Workers

The project includes Cloudflare Workers support via `@opennextjs/cloudflare`:

```typescript
// next.config.ts includes:
import { initOpenNextCloudflareForDev } from "@opennextjs/cloudflare"
initOpenNextCloudflareForDev()
```

**Benefits:**
- Edge runtime capabilities
- Access to Cloudflare bindings
- Type safety with `@cloudflare/workers-types`

## Common Tasks

### Adding a New Page

1. Create page directory: `src/app/new-page/`
2. Add `page.tsx`:
```typescript
export default function NewPage() {
  return <div>New Page</div>
}
```
3. For protected routes: Already covered by `AuthGuard`
4. For public routes: Add to `publicRoutes` in `auth-guard.tsx`

### Adding a New Component

1. Create in appropriate directory:
   - UI components: `src/components/ui/` (via shadcn)
   - Feature components: `src/components/`
2. Use TypeScript for props
3. Export from file

### Adding Authentication to API Routes

```typescript
// If creating API routes (app/api/*)
import { getMemberstack } from "@/lib/memberstack"

export async function GET(request: Request) {
  // Get member info server-side would require secret key
  // Most auth operations are client-side with Memberstack
}
```

**Note:** Most authentication with Memberstack happens client-side. Server-side operations would require the secret key and Memberstack's server SDK.

### Modifying the Auth Guard

To change public/protected route behavior:

**File:** `src/components/auth-guard.tsx`

```typescript
// Add new public route
const publicRoutes = ["/login", "/signup", "/forgot-password", "/reset-password", "/new-public-route"]
```

### Adding Custom Member Fields

When signing up or updating profile:

```typescript
await memberstack.updateMember({
  customFields: {
    "first-name": firstName,
    "last-name": lastName,
    "custom-field": value,
  },
})
```

**Note:** Custom fields must be defined in Memberstack dashboard first.

## Important Files

### Configuration Files

- **`next.config.ts`** - Next.js configuration (basePath: "/app")
- **`tsconfig.json`** - TypeScript configuration (path aliases)
- **`tailwind.config.ts`** - Tailwind CSS configuration
- **`components.json`** - shadcn/ui configuration
- **`webflow.json`** - Webflow Cloud settings
- **`wrangler.json`** - Cloudflare Workers configuration
- **`package.json`** - Dependencies and scripts

### Core Application Files

- **`src/app/layout.tsx`** - Root layout with AuthGuard and fonts
- **`src/components/auth-guard.tsx`** - Authentication wrapper
- **`src/lib/memberstack.ts`** - Memberstack initialization
- **`src/lib/utils.ts`** - Utility functions

### Entry Points

- **`src/app/page.tsx`** - Root page (minimal, redirects handled by AuthGuard)
- **`src/app/dashboard/page.tsx`** - Main dashboard after login

## Best Practices

### When Working on This Codebase

1. **Always use the `getMemberstack()` helper** - Never initialize Memberstack directly
2. **Mark client components with `"use client"`** - Especially when using hooks or Memberstack
3. **Use path aliases** - `@/` instead of relative imports
4. **Follow existing patterns** - Match the style of existing auth forms
5. **Test authentication flows** - Login, signup, password reset before committing
6. **Respect the basePath** - Remember all routes are under `/app`
7. **Use TypeScript** - Add proper types for props and state
8. **Handle loading and error states** - Follow form component patterns
9. **Don't modify ui/ components directly** - Regenerate with shadcn if needed
10. **Check Memberstack docs** - For API methods: https://docs.memberstack.com/

### Security Considerations

1. **Never expose secret keys** - Only `NEXT_PUBLIC_*` variables in client code
2. **Validate on both client and server** - If adding API routes
3. **Use Memberstack's built-in security** - Don't roll your own auth
4. **Keep dependencies updated** - Regular `npm audit`
5. **Don't store sensitive data in localStorage** - Use Memberstack's secure storage

### Performance

1. **Use Server Components where possible** - Only use `"use client"` when necessary
2. **Optimize images** - Use Next.js `<Image>` component
3. **Lazy load heavy components** - Use dynamic imports
4. **Monitor bundle size** - Keep dependencies lean

### Accessibility

1. **Use semantic HTML** - Radix UI provides good defaults
2. **Test keyboard navigation** - Tab through forms
3. **Provide error messages** - Use ARIA attributes
4. **Test with screen readers** - shadcn components are accessible by default

## Debugging

### Common Issues

**"Memberstack can only be used on the client side"**
- Solution: Add `"use client"` directive to component

**404 on /app routes**
- Solution: Ensure Webflow site is published
- Check basePath configuration

**Authentication not working**
- Verify environment variables are set
- Check both keys are from same Memberstack app/mode
- Verify public key starts with `NEXT_PUBLIC_`

**Build errors with Cloudflare**
- Run `npm run cf-typegen` to regenerate types
- Check `wrangler.json` configuration

### Logging

For debugging Memberstack:

```typescript
const memberstack = await getMemberstack()
const { data: member } = await memberstack.getCurrentMember()
console.log("Current member:", member)
```

## Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Memberstack Documentation](https://docs.memberstack.com/)
- [shadcn/ui Documentation](https://ui.shadcn.com/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Webflow Cloud Documentation](https://developers.webflow.com/webflow-cloud)
- [Radix UI Documentation](https://www.radix-ui.com/)

## Quick Reference

### Memberstack API Methods

```typescript
const memberstack = await getMemberstack()

// Authentication
await memberstack.loginMemberEmailPassword({ email, password })
await memberstack.loginWithProvider({ provider: "google" })
await memberstack.signupMemberEmailPassword({ email, password, customFields })
await memberstack.logout()

// Password Management
await memberstack.sendMemberResetPasswordEmail({ email })
await memberstack.resetMemberPassword({ token, newPassword })

// Member Management
const { data: member } = await memberstack.getCurrentMember()
await memberstack.updateMember({ customFields: {...} })
await memberstack.updateMemberAuth({ email, oldPassword, newPassword })
```

### Common Components

```typescript
// UI Components
import { Button } from "@/components/ui/button"
import { Input } from "@/components/ui/input"
import { Label } from "@/components/ui/label"
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card"

// Utilities
import { cn } from "@/lib/utils"

// Navigation
import { useRouter } from "next/navigation"
import Link from "next/link"
```

## Version Information

- **Last Updated:** 2025-12-09
- **Next.js Version:** 15.2.5
- **React Version:** 19.0.0
- **Memberstack Version:** 2.0.1
- **Node.js Required:** 20.0.0+

---

**For AI Assistants:** This document should be your primary reference when working on this codebase. Follow the established patterns, use the correct helper functions, and maintain consistency with existing code. When in doubt, examine similar existing components for guidance.
