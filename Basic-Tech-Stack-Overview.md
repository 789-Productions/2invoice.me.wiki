Below is a **single-file GitHub Wiki page** you can paste into your repo’s wiki (e.g., `Home.md`).
It contains the complete **architecture, setup guide, and all source files** for the starter:

* **Next.js (App Router) + TypeScript + Prisma + MySQL + Auth.js + Nodemailer + PDFKit + next‑intl**
* Ready for **local Docker** POC and **cheap production** (single VPS) with a clean path to **serverless**.

---

# Invoicer Starter – Next.js (App Router) + TS + Prisma + MySQL + Auth.js + Nodemailer + PDFKit + next‑intl

**Status:** MVP template
**Goals:** Cost‑effective, mobile‑responsive invoicing app for freelancers; public invoice links, PDF/email, i18n (en/es), MySQL, simple auth now + OAuth later; local POC → easy to scale.

---

## Table of Contents

1. [[Overview](https://github.com/789-Productions/2invoice.me/wiki/_new#overview)](#overview)
2. [[Architecture](https://github.com/789-Productions/2invoice.me/wiki/_new#architecture)](#architecture)
3. [[Stack & Benefits](https://github.com/789-Productions/2invoice.me/wiki/_new#stack--benefits)](#stack--benefits)
4. [[Directory Layout](https://github.com/789-Productions/2invoice.me/wiki/_new#directory-layout)](#directory-layout)
5. [[Quick Start (Docker)](https://github.com/789-Productions/2invoice.me/wiki/_new#quick-start-docker)](#quick-start-docker)
6. [[Environment Variables](https://github.com/789-Productions/2invoice.me/wiki/_new#environment-variables)](#environment-variables)
7. [[All Source Files (Copy/Paste)](https://github.com/789-Productions/2invoice.me/wiki/_new#all-source-files-copypaste)](#all-source-files-copypaste)

   * [`[package.json](https://github.com/789-Productions/2invoice.me/wiki/_new#packagejson)`](#packagejson)
   * [`[tsconfig.json](https://github.com/789-Productions/2invoice.me/wiki/_new#tsconfigjson)`](#tsconfigjson)
   * [`[next.config.mjs](https://github.com/789-Productions/2invoice.me/wiki/_new#nextconfigmjs)`](#nextconfigmjs)
   * [`[.env.example](https://github.com/789-Productions/2invoice.me/wiki/_new#envexample)`](#envexample)
   * [`[Dockerfile](https://github.com/789-Productions/2invoice.me/wiki/_new#dockerfile)`](#dockerfile)
   * [`[docker-compose.yml](https://github.com/789-Productions/2invoice.me/wiki/_new#docker-composeyml)`](#docker-composeyml)
   * [`[prisma/schema.prisma](https://github.com/789-Productions/2invoice.me/wiki/_new#prismaschemeprisma)`](#prismaschemeprisma)
   * [`[lib/db.ts](https://github.com/789-Productions/2invoice.me/wiki/_new#libdbts)`](#libdbts)
   * [`[lib/auth.ts](https://github.com/789-Productions/2invoice.me/wiki/_new#libauthts)`](#libauthts)
   * [`[lib/mail.ts](https://github.com/789-Productions/2invoice.me/wiki/_new#libmailts)`](#libmailts)
   * [`[lib/i18n.ts](https://github.com/789-Productions/2invoice.me/wiki/_new#libi18nts)`](#libi18nts)
   * [`[messages/en.json](https://github.com/789-Productions/2invoice.me/wiki/_new#messagesenjson)`](#messagesenjson) & [`[messages/es.json](https://github.com/789-Productions/2invoice.me/wiki/_new#messagesesjson)`](#messagesesjson)
   * [`[middleware.ts](https://github.com/789-Productions/2invoice.me/wiki/_new#middlewarets)`](#middlewarets)
   * App Router pages & routes:

     * `app/(marketing)/page.tsx`
     * `app/[locale]/layout.tsx`
     * `app/[locale]/page.tsx`
     * `app/[locale]/auth/signin/page.tsx`
     * `app/[locale]/dashboard/actions.ts`
     * `app/[locale]/dashboard/page.tsx`
     * `app/[locale]/invoices/[token]/page.tsx`
     * `app/api/auth/[...nextauth]/route.ts`
     * `app/api/invoices/[id]/pdf/route.ts`
     * `app/api/invoices/[id]/email/route.ts`
   * [`[scripts/seed.ts](https://github.com/789-Productions/2invoice.me/wiki/_new#scriptsseedts)`](#scriptsseedts)
8. [[How It All Connects](https://github.com/789-Productions/2invoice.me/wiki/_new#how-it-all-connects)](#how-it-all-connects)
9. [[Security Checklist](https://github.com/789-Productions/2invoice.me/wiki/_new#security-checklist)](#security-checklist)
10. [[Deployment Options](https://github.com/789-Productions/2invoice.me/wiki/_new#deployment-options)](#deployment-options)
11. [[Observability & Scaling](https://github.com/789-Productions/2invoice.me/wiki/_new#observability--scaling)](#observability--scaling)
12. [[Roadmap](https://github.com/789-Productions/2invoice.me/wiki/_new#roadmap)](#roadmap)
13. [[Troubleshooting](https://github.com/789-Productions/2invoice.me/wiki/_new#troubleshooting)](#troubleshooting)

---

## Overview

This starter demonstrates a **full‑stack, single‑repo** architecture with:

* **Next.js App Router** for SSR/SSG/ISR, API Route Handlers, and Server Actions.
* **Prisma + MySQL** for relational invoice data & Auth.js tables.
* **Auth.js** (NextAuth v5) with **Credentials** now; add **OAuth** later without rewrites.
* **PDFKit** for server‑side PDF generation.
* **Nodemailer** for email (MailHog in dev, SES in prod).
* **next‑intl** for i18n (English & Spanish included).
* **Docker Compose** for local dev: `web + MySQL + MailHog`.

**Cost Focus:**
Start on **one small VPS** (or even free static + tiny API VM). DB is the primary cost at scale; app layer horizontally scales; use SSG/ISR to keep rendering costs low.

---

## Architecture

```
Browser
  │
  ├─► Next.js SSR/SSG pages: /[locale]/..., /[locale]/invoices/[token]
  │     └─ Server Components fetch via Prisma → MySQL
  │
  ├─► API Route Handlers:
  │     /api/auth/[...nextauth]         (Auth.js)
  │     /api/invoices/:id/pdf           (PDFKit streaming)
  │     /api/invoices/:id/email         (Nodemailer + PDF attachment)
  │
  └─► Server Actions (App Router):
        Create/update invoice, write via Prisma

MySQL  ⇄  Prisma ORM (typed client)
SMTP   ⇄  Nodemailer (MailHog dev / SES prod)
```

**Public invoice links** use a random **token** to render read‑only SSR pages without login.
**Auth** uses JWT sessions (cheap, minimal DB chatter).
**i18n** uses locale‑prefixed routes (`/en`, `/es`) via middleware.

---

## Stack & Benefits

* **Next.js (App Router):** SSR/SSG/ISR for **SEO + speed**, API routes, **Server Actions** to reduce boilerplate.
* **TypeScript:** Safer refactors, typed Prisma client, lower bug rate.
* **Prisma + MySQL:** Schema‑first, typed queries, easy migrations; cheap & proven database.
* **Auth.js:** Credentials now, **OAuth later** with minimal config change.
* **PDFKit:** Lightweight server‑side PDF generation (no headless browser).
* **Nodemailer:** SMTP for dev; **SES** in prod for pennies.
* **next‑intl:** Clean App Router i18n for `/en` & `/es`.

---

## Directory Layout

```
app/
  (marketing)/page.tsx
  [locale]/layout.tsx
  [locale]/page.tsx
  [locale]/auth/signin/page.tsx
  [locale]/dashboard/page.tsx
  [locale]/invoices/[token]/page.tsx
  api/auth/[...nextauth]/route.ts
  api/invoices/[id]/pdf/route.ts
  api/invoices/[id]/email/route.ts
lib/
  auth.ts
  db.ts
  i18n.ts
  mail.ts
messages/
  en.json
  es.json
prisma/
  schema.prisma
scripts/
  seed.ts
Dockerfile
docker-compose.yml
.env.example
next.config.mjs
tsconfig.json
package.json
```

---

## Quick Start (Docker)

1. Create a new repo; add this wiki page.
2. Create project files matching **All Source Files** below.
3. Copy `.env.example` → `.env`.
4. Start services:

   ```bash
   docker compose up --build -d
   ```
5. **Migrate & seed** (from host):

   ```bash
   npm install
   npm run prisma:generate
   DATABASE_URL="mysql://app:app@127.0.0.1:3306/invoicer" npx prisma migrate dev --name init
   npm run seed
   ```
6. Open:

   * App: [http://localhost:3000/en](http://localhost:3000/en)
   * MailHog: [http://localhost:8025/](http://localhost:8025)

**Demo login:** `demo@example.com` / `demo1234`.

---

## Environment Variables

* `DATABASE_URL` – MySQL DSN (local `mysql://app:app@localhost:3306/invoicer`)
* `NEXTAUTH_URL` – e.g., `http://localhost:3000`
* `NEXTAUTH_SECRET` – long random string (required in prod)
* `BASE_URL` – used to generate public invoice links in emails
* `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` – mail transport (MailHog in dev, SES in prod)

---

## All Source Files (Copy/Paste)

> Create these files exactly as shown.

### `package.json`

```json
{
  "name": "invoicer-starter",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "echo \"(lint omitted in starter)\"",
    "prisma:generate": "prisma generate",
    "prisma:migrate": "prisma migrate dev --name init",
    "prisma:deploy": "prisma migrate deploy",
    "seed": "tsx scripts/seed.ts"
  },
  "dependencies": {
    "@prisma/client": "^5.14.0",
    "bcryptjs": "^2.4.3",
    "next": "^14.2.0",
    "next-auth": "^5.0.0",
    "next-intl": "^3.10.0",
    "nodemailer": "^6.9.13",
    "pdfkit": "^0.15.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "@types/bcryptjs": "^2.4.2",
    "@types/node": "^20.12.7",
    "@types/nodemailer": "^6.4.14",
    "@types/pdfkit": "^0.13.6",
    "@types/react": "^18.2.66",
    "@types/react-dom": "^18.2.22",
    "prisma": "^5.14.0",
    "tsx": "^4.7.0",
    "typescript": "^5.4.5"
  }
}
```

### `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "allowJs": false,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "baseUrl": ".",
    "paths": { "@/*": ["*"] },
    "types": ["node"]
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", "**/*.cjs", "**/*.mjs"],
  "exclude": ["node_modules"]
}
```

### `next.config.mjs`

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  experimental: {
    serverActions: { allowedOrigins: ["*"] }
  }
};

export default nextConfig;
```

### `.env.example`

```bash
DATABASE_URL="mysql://app:app@localhost:3306/invoicer"
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="replace-with-long-random-string"
BASE_URL="http://localhost:3000"

# Dev SMTP (MailHog) or prod (SES/SendGrid)
SMTP_HOST="127.0.0.1"
SMTP_PORT="1025"
SMTP_USER=""
SMTP_PASS=""
```

### `Dockerfile`

```dockerfile
FROM node:20-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM node:20-alpine AS build
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/.next/standalone ./
COPY --from=build /app/.next/static ./.next/static
COPY --from=build /app/public ./public
EXPOSE 3000
CMD ["node", "server.js"]
```

### `docker-compose.yml`

```yaml
version: "3.9"
services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: invoicer
      MYSQL_USER: app
      MYSQL_PASSWORD: app
    ports: ["3306:3306"]
    command: ["mysqld", "--character-set-server=utf8mb4", "--collation-server=utf8mb4_0900_ai_ci"]
    volumes:
      - dbdata:/var/lib/mysql

  mailhog:
    image: mailhog/mailhog
    ports: ["8025:8025", "1025:1025"]

  web:
    build: .
    environment:
      DATABASE_URL: mysql://app:app@db:3306/invoicer
      NEXTAUTH_URL: http://localhost:3000
      NEXTAUTH_SECRET: dev-secret-change-me
      BASE_URL: http://localhost:3000
      SMTP_HOST: mailhog
      SMTP_PORT: 1025
      SMTP_USER: ""
      SMTP_PASS: ""
      NODE_ENV: development
    ports: ["3000:3000"]
    depends_on: [db, mailhog]

volumes:
  dbdata:
```

### `prisma/schema.prisma`

```prisma
datasource db { provider = "mysql"; url = env("DATABASE_URL") }
generator client { provider = "prisma-client-js" }

model User {
  id            String    @id @default(cuid())
  name          String?
  email         String?   @unique
  emailVerified DateTime?
  image         String?
  passwordHash  String?
  createdAt     DateTime  @default(now())
  accounts      Account[]
  sessions      Session[]
  clients       Client[]
  invoices      Invoice[]
}

model Account {
  id                String  @id @default(cuid())
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String? @db.Text
  access_token      String? @db.Text
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String? @db.Text
  session_state     String?
  user User @relation(fields: [userId], references: [id], onDelete: Cascade)
  @@unique([provider, providerAccountId])
}

model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime
  user User @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model VerificationToken {
  identifier String
  token      String   @unique
  expires    DateTime
  @@unique([identifier, token])
}

model Client {
  id        Int      @id @default(autoincrement())
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  name      String
  email     String
  locale    String   @default("en")
  currency  String   @default("USD")
  createdAt DateTime @default(now())
  invoices  Invoice[]
}

model Invoice {
  id         Int           @id @default(autoincrement())
  userId     String
  clientId   Int
  number     String
  token      String        @unique
  issueDate  DateTime
  dueDate    DateTime
  currency   String        @default("USD")
  notes      String?
  createdAt  DateTime      @default(now())
  user       User          @relation(fields: [userId], references: [id], onDelete: Cascade)
  client     Client        @relation(fields: [clientId], references: [id], onDelete: Cascade)
  items      InvoiceItem[]
  totalCents Int
}

model InvoiceItem {
  id          Int     @id @default(autoincrement())
  invoiceId   Int
  description String
  quantity    Int
  unitCents   Int
  invoice     Invoice @relation(fields: [invoiceId], references: [id], onDelete: Cascade)
}

@@index([userId])
@@index([clientId])
```

### `lib/db.ts`

```ts
import { PrismaClient } from "@prisma/client";

const globalForPrisma = global as unknown as { prisma?: PrismaClient };

export const prisma =
  globalForPrisma.prisma ||
  new PrismaClient({
    log: process.env.NODE_ENV === "development" ? ["query", "error", "warn"] : ["error"],
  });

if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma;
```

### `lib/auth.ts`

```ts
import NextAuth, { type NextAuthConfig } from "next-auth";
import Credentials from "next-auth/providers/credentials";
import { prisma } from "./db";
import bcrypt from "bcryptjs";

export const authConfig: NextAuthConfig = {
  session: { strategy: "jwt" },
  providers: [
    Credentials({
      name: "Credentials",
      credentials: { email: {}, password: {} },
      async authorize(creds) {
        if (!creds?.email || !creds?.password) return null;
        const user = await prisma.user.findUnique({ where: { email: creds.email as string } });
        if (!user?.passwordHash) return null;
        const ok = await bcrypt.compare(creds.password as string, user.passwordHash);
        return ok ? { id: user.id, email: user.email ?? "" } : null;
      },
    }),
    // Add OAuth later, e.g.:
    // GoogleProvider({ clientId: "", clientSecret: "" }),
  ],
  callbacks: {
    async jwt({ token, user }) {
      if (user) token.userId = (user as any).id;
      return token;
    },
    async session({ session, token }) {
      if (token?.userId) (session as any).userId = token.userId as string;
      return session;
    },
  },
};

export const { auth, signIn, signOut, handlers } = NextAuth(authConfig);
```

### `lib/mail.ts`

```ts
import nodemailer from "nodemailer";

export const mailer = process.env.NODE_ENV === "development"
  ? nodemailer.createTransport({
      host: process.env.SMTP_HOST || "127.0.0.1",
      port: Number(process.env.SMTP_PORT || 1025),
      secure: false
    })
  : nodemailer.createTransport({
      host: process.env.SMTP_HOST,
      port: Number(process.env.SMTP_PORT || 587),
      secure: false,
      auth: { user: process.env.SMTP_USER, pass: process.env.SMTP_PASS },
    });
```

### `lib/i18n.ts`

```ts
import { getRequestConfig } from "next-intl/server";

export default getRequestConfig(async ({ locale }) => ({
  messages: (await import(`@/messages/${locale}.json`)).default
}));
```

### `messages/en.json`

```json
{
  "appName": "Invoicer",
  "invoice": "Invoice",
  "send": "Send",
  "total": "Total",
  "signIn": "Sign in",
  "email": "Email",
  "password": "Password",
  "createInvoice": "Create Invoice",
  "dashboard": "Dashboard",
  "logout": "Log out",
  "login": "Log in",
  "publicLink": "Public link"
}
```

### `messages/es.json`

```json
{
  "appName": "Facturador",
  "invoice": "Factura",
  "send": "Enviar",
  "total": "Total",
  "signIn": "Iniciar sesión",
  "email": "Correo",
  "password": "Contraseña",
  "createInvoice": "Crear Factura",
  "dashboard": "Panel",
  "logout": "Cerrar sesión",
  "login": "Iniciar sesión",
  "publicLink": "Enlace público"
}
```

### `middleware.ts`

```ts
import createMiddleware from "next-intl/middleware";

export default createMiddleware({
  locales: ["en", "es"],
  defaultLocale: "en"
});

export const config = { matcher: ["/", "/(en|es)/:path*"] };
```

### `app/(marketing)/page.tsx`

```tsx
export default function MarketingHome() {
  return (
    <main>
      <h1>Invoicer Starter</h1>
      <p>Use /en or /es. Sign in, create clients & invoices, send emails, and share public links.</p>
    </main>
  );
}
```

### `app/[locale]/layout.tsx`

```tsx
import { NextIntlClientProvider } from "next-intl";
import i18n from "@/lib/i18n";
import Link from "next/link";

export const metadata = { title: "Invoicer" };

export default async function LocaleLayout({
  children, params: { locale }
}: { children: React.ReactNode; params: { locale: string } }) {
  const { messages } = await i18n({ locale });
  return (
    <html lang={locale}>
      <body>
        <nav style={{ display: "flex", gap: 12, padding: 12, borderBottom: "1px solid #eee" }}>
          <Link href={`/${locale}`}>Home</Link>
          <Link href={`/${locale}/dashboard`}>Dashboard</Link>
          <Link href={`/${locale}/auth/signin`}>Sign in</Link>
        </nav>
        <NextIntlClientProvider locale={locale} messages={messages}>
          <div style={{ maxWidth: 960, margin: "0 auto", padding: 16 }}>{children}</div>
        </NextIntlClientProvider>
      </body>
    </html>
  );
}
```

### `app/[locale]/page.tsx`

```tsx
export default function HomeLocale() {
  return (
    <main>
      <h1>Welcome</h1>
      <p>Go to Dashboard to try the demo.</p>
    </main>
  );
}
```

### `app/[locale]/auth/signin/page.tsx`

```tsx
"use client";

import { useState } from "react";
import { signIn } from "next-auth/react";
import { useRouter, useParams } from "next/navigation";

export default function SignInPage() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState<string | null>(null);
  const router = useRouter();
  const params = useParams<{ locale: string }>();
  const locale = params?.locale || "en";

  async function onSubmit(e: React.FormEvent) {
    e.preventDefault();
    setError(null);
    const res = await signIn("credentials", { email, password, redirect: false });
    if (res?.ok) router.push(`/${locale}/dashboard`);
    else setError(res?.error || "Invalid credentials");
  }

  return (
    <main>
      <h1>Sign in</h1>
      <form onSubmit={onSubmit} style={{ display: "grid", gap: 8, maxWidth: 320 }}>
        <input placeholder="Email" value={email} onChange={(e) => setEmail(e.target.value)} />
        <input placeholder="Password" type="password" value={password} onChange={(e) => setPassword(e.target.value)} />
        <button type="submit">Sign in</button>
        {error && <p style={{ color: "red" }}>{error}</p>}
      </form>
      <p>Seed the demo user first (see README) or add sign-up.</p>
    </main>
  );
}
```

### `app/[locale]/dashboard/actions.ts`

```ts
"use server";

import { prisma } from "@/lib/db";
import crypto from "crypto";
import { auth } from "@/lib/auth";

export async function createInvoiceAction(prevState: any, formData: FormData) {
  const session = await auth();
  if (!session?.userId) return { ok: false, error: "Unauthorized" };

  const clientId = Number(formData.get("clientId"));
  const number = String(formData.get("number"));
  const currency = String(formData.get("currency") || "USD");
  const issueDate = new Date(String(formData.get("issueDate")));
  const dueDate = new Date(String(formData.get("dueDate")));
  const items = JSON.parse(String(formData.get("items") ?? "[]")) as Array<{
    description: string; quantity: number; unitCents: number;
  }>;

  const token = crypto.randomBytes(24).toString("base64url");
  const totalCents = items.reduce((sum, it) => sum + it.quantity * it.unitCents, 0);

  await prisma.invoice.create({
    data: {
      userId: session.userId as string,
      clientId,
      number,
      token,
      currency,
      issueDate,
      dueDate,
      totalCents,
      items: { createMany: { data: items } }
    }
  });

  return { ok: true };
}
```

### `app/[locale]/dashboard/page.tsx`

```tsx
import { prisma } from "@/lib/db";
import { auth } from "@/lib/auth";
import { createInvoiceAction } from "./actions";
import { redirect } from "next/navigation";

export default async function DashboardPage({ params }: { params: { locale: string } }) {
  const session = await auth();
  if (!session?.userId) redirect(`/${params.locale}/auth/signin`);

  const clients = await prisma.client.findMany({ where: { userId: session.userId as string } });
  const invoices = await prisma.invoice.findMany({
    where: { userId: session.userId as string },
    include: { client: true }, orderBy: { createdAt: "desc" }, take: 10
  });

  const baseUrl = process.env.BASE_URL || "http://localhost:3000";
  async function create(formData: FormData) {
    "use server";
    return await createInvoiceAction({}, formData);
  }

  return (
    <main>
      <h1>Dashboard</h1>

      <section style={{ marginTop: 16 }}>
        <h2>Create invoice</h2>
        <form action={create} style={{ display: "grid", gap: 8, maxWidth: 600 }}>
          <label>Client
            <select name="clientId">
              {clients.map(c => <option key={c.id} value={c.id}>{c.name} ({c.email})</option>)}
            </select>
          </label>
          <label>Number <input name="number" defaultValue={`INV-${Date.now()}`} /></label>
          <label>Currency <input name="currency" defaultValue="USD" /></label>
          <label>Issue Date <input type="date" name="issueDate" defaultValue={new Date().toISOString().slice(0,10)} /></label>
          <label>Due Date <input type="date" name="dueDate" defaultValue={new Date(Date.now()+7*864e5).toISOString().slice(0,10)} /></label>
          <label>Items JSON <textarea name="items" rows={4} defaultValue='[{"description":"Service","quantity":1,"unitCents":5000}]' /></label>
          <button type="submit">Create</button>
        </form>
      </section>

      <section style={{ marginTop: 24 }}>
        <h2>Recent invoices</h2>
        <ul>
          {invoices.map(inv => (
            <li key={inv.id}>
              #{inv.number} — {inv.client.name} — {(inv.totalCents/100).toFixed(2)} {inv.currency}
              {" | "}
              <a href={`${baseUrl}/${params.locale}/invoices/${inv.token}`} target="_blank">Public link</a>
              {" | "}
              <a href={`/api/invoices/${inv.id}/pdf`} target="_blank">PDF</a>
              {" | "}
              <form action={`/api/invoices/${inv.id}/email`} method="post" style={{ display: "inline" }}>
                <button type="submit">Email</button>
              </form>
            </li>
          ))}
        </ul>
      </section>
    </main>
  );
}
```

### `app/[locale]/invoices/[token]/page.tsx`

```tsx
export const runtime = "nodejs";
import { prisma } from "@/lib/db";
import { notFound } from "next/navigation";

export default async function InvoicePublicPage({ params }: { params: { token: string, locale: string } }) {
  const invoice = await prisma.invoice.findUnique({
    where: { token: params.token },
    include: { client: true, items: true }
  });
  if (!invoice) return notFound();

  const fmt = new Intl.NumberFormat(params.locale === "es" ? "es-ES" : "en-US", {
    style: "currency", currency: invoice.currency
  });

  return (
    <main>
      <h1>Invoice #{invoice.number}</h1>
      <p><strong>Bill To:</strong> {invoice.client.name} ({invoice.client.email})</p>
      <p>Issue: {invoice.issueDate.toDateString()} | Due: {invoice.dueDate.toDateString()}</p>
      <ul>
        {invoice.items.map(it => (
          <li key={it.id}>
            {it.description} × {it.quantity} — {fmt.format(it.unitCents * it.quantity / 100)}
          </li>
        ))}
      </ul>
      <h2>Total: {fmt.format(invoice.totalCents / 100)}</h2>
    </main>
  );
}
```

### `app/api/auth/[...nextauth]/route.ts`

```ts
export { handlers as GET, handlers as POST } from "@/lib/auth";
```

### `app/api/invoices/[id]/pdf/route.ts`

```ts
export const runtime = "nodejs";
import { prisma } from "@/lib/db";
import PDFDocument from "pdfkit";

export async function GET(_: Request, { params }: { params: { id: string } }) {
  const invoiceId = Number(params.id);
  const inv = await prisma.invoice.findUnique({
    where: { id: invoiceId }, include: { client: true, items: true }
  });
  if (!inv) return new Response("Not found", { status: 404 });

  const stream = new ReadableStream({
    start(controller) {
      const doc = new PDFDocument({ size: "A4", margin: 36 });
      const chunks: Buffer[] = [];
      doc.on("data", (c) => chunks.push(c));
      doc.on("end", () => {
        controller.enqueue(new Uint8Array(Buffer.concat(chunks)));
        controller.close();
      });

      doc.fontSize(18).text(`Invoice #${inv.number}`, { align: "right" });
      doc.moveDown();
      doc.fontSize(12).text(`Bill To: ${inv.client.name} <${inv.client.email}>`);
      doc.text(`Issue: ${inv.issueDate.toDateString()}  Due: ${inv.dueDate.toDateString()}`);
      doc.moveDown();

      inv.items.forEach((it) => {
        const amt = (it.unitCents * it.quantity) / 100;
        doc.text(`${it.description} × ${it.quantity}  -  ${inv.currency} ${amt.toFixed(2)}`);
      });

      doc.moveDown();
      doc.fontSize(14).text(`Total: ${inv.currency} ${(inv.totalCents/100).toFixed(2)}`, { align: "right" });
      doc.end();
    }
  });

  return new Response(stream, {
    headers: {
      "Content-Type": "application/pdf",
      "Content-Disposition": `inline; filename=invoice-${inv.number}.pdf`
    }
  });
}
```

### `app/api/invoices/[id]/email/route.ts`

```ts
export const runtime = "nodejs";
import { prisma } from "@/lib/db";
import { mailer } from "@/lib/mail";
import PDFDocument from "pdfkit";

export async function POST(_: Request, { params }: { params: { id: string } }) {
  const id = Number(params.id);
  const inv = await prisma.invoice.findUnique({
    where: { id }, include: { client: true, items: true }
  });
  if (!inv) return new Response("Not found", { status: 404 });

  // Build PDF buffer
  const pdfBuf = await new Promise<Buffer>((resolve) => {
    const doc = new PDFDocument({ size: "A4", margin: 36 });
    const chunks: Buffer[] = [];
    doc.on("data", (c) => chunks.push(c));
    doc.on("end", () => resolve(Buffer.concat(chunks)));
    doc.fontSize(18).text(`Invoice #${inv.number}`, { align: "right" });
    doc.moveDown();
    doc.fontSize(12).text(`Bill To: ${inv.client.name} <${inv.client.email}>`);
    doc.text(`Issue: ${inv.issueDate.toDateString()}  Due: ${inv.dueDate.toDateString()}`);
    doc.moveDown();
    inv.items.forEach((it) => {
      const amt = (it.unitCents * it.quantity) / 100;
      doc.text(`${it.description} × ${it.quantity}  -  ${inv.currency} ${amt.toFixed(2)}`);
    });
    doc.moveDown();
    doc.fontSize(14).text(`Total: ${inv.currency} ${(inv.totalCents/100).toFixed(2)}`, { align: "right" });
    doc.end();
  });

  const baseUrl = process.env.BASE_URL || "http://localhost:3000";
  const viewUrl = `${baseUrl}/en/invoices/${inv.token}`; // or use locale

  await mailer.sendMail({
    from: "no-reply@yourapp.com",
    to: inv.client.email,
    subject: `Invoice #${inv.number}`,
    html: `Please view your invoice <a href="${viewUrl}">here</a>.`,
    attachments: [{ filename: `invoice-${inv.number}.pdf`, content: pdfBuf }]
  });

  return new Response(JSON.stringify({ ok: true }), { headers: { "Content-Type": "application/json" } });
}
```

### `scripts/seed.ts`

```ts
import { prisma } from "../lib/db";
import bcrypt from "bcryptjs";

async function main() {
  const email = "demo@example.com";
  const passwordHash = await bcrypt.hash("demo1234", 10);

  const user = await prisma.user.upsert({
    where: { email },
    update: {},
    create: { email, passwordHash }
  });

  const client = await prisma.client.create({
    data: {
      userId: user.id,
      name: "ACME Corp",
      email: "billing@acme.test",
      locale: "en",
      currency: "USD"
    }
  });

  console.log("Seeded user:", user.email);
  console.log("Client id:", client.id);
}

main().then(() => process.exit(0)).catch((e) => {
  console.error(e);
  process.exit(1);
});
```

---

## How It All Connects

* **Auth flow:** `app/api/auth/[...nextauth]` handles sign‑in; `lib/auth.ts` defines a Credentials provider (bcrypt‑verified). Sessions are **JWT**-based. Add Google/etc. later by adding providers.
* **Data access:** All reads/writes go through **Prisma** (`lib/db.ts`) to **MySQL** with schema in `prisma/schema.prisma`. Ensure row‑level checks (e.g., `where: { userId: session.userId }`) for multi‑tenancy safety.
* **Invoice sharing:** A CSPRNG **token** is stored on the invoice. `/[locale]/invoices/[token]` SSR page renders read‑only data for clients without login.
* **PDFs:** API route builds a **PDFKit** doc and streams it. No browser needed server‑side beyond Node.
* **Email:** API route builds a PDF buffer and sends it via **Nodemailer** to SMTP (MailHog in dev; SES/SendGrid in prod).
* **i18n:** `next‑intl` middleware maps `/en` and `/es`; `layout.tsx` wraps pages with locale messages.

---

## Security Checklist

* Use **HTTPS** in production; set `NEXTAUTH_SECRET` and strong cookie settings.
* Hash passwords with **bcrypt/Argon2** (bcrypt used here).
* Enforce **row‑level auth** filters on all Prisma queries.
* Use **unguessable tokens** (crypto random) for public invoice links; consider expiry if desired.
* Add **rate limiting** (login, email endpoints).
* Apply security headers (CSP, X‑Content‑Type‑Options, etc.) via middleware or reverse proxy.
* Store secrets in a secure store (e.g., AWS Secrets Manager) in prod.

---

## Deployment Options

### Single VPS (cheapest)

* Run the built image behind Nginx/Caddy.
* MySQL on same VM (MVP) or managed (HA/backups).
* `prisma migrate deploy` on startup.

### Serverless (Vercel/Netlify)

* Prefer **SSG/ISR** for public invoice pages to reduce SSR cost.
* Use **Prisma Data Proxy** or **RDS Proxy** to pool DB connections.
* Ensure PDF/Email routes run on **Node runtime** (not Edge).

---

## Observability & Scaling

* **Logs:** pino or console; ship to ELK/OpenSearch/CloudWatch.
* **Metrics/Tracing:** OpenTelemetry (`instrumentation.ts`) if desired.
* **Queues later:** BullMQ (Redis) or SQS for bulk email/PDF jobs.
* **DB:** Index on `(userId)`, `(clientId)`, `(token)`; add read replicas later.
* **Caching:** `Cache-Control` for public invoice SSR; consider ISR; small in‑process caches where helpful.
* **Backups:** Nightly DB backups (or managed DB snapshots).

---

## Roadmap

* Client CRUD UI & validation (zod).
* Sign‑up + password reset.
* OAuth providers in Auth.js.
* Improved PDF template (branding, tables, taxes).
* Background email sending with a queue.
* Optional S3 for PDF archival.

---

## Troubleshooting

* **Auth fails in dev:** Make sure `NEXTAUTH_URL` is `http://localhost:3000` and `NEXTAUTH_SECRET` is set.
* **Migrations fail:** Confirm MySQL is running (`docker ps`), creds in `.env`, and port `3306` is exposed.
* **No emails received:** Open MailHog UI at `http://localhost:8025`; in prod, verify SES domain & credentials.
* **Blank PDF:** Ensure routes declare `export const runtime = "nodejs";` and server logs show `pdfkit` writing.

---

**Questions or want me to extend this wiki with Client CRUD / Sign‑Up / OAuth?**
Tell me the priority and I’ll provide the patch-ready sections.