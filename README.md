# Next.js — Complete Beginner Notes

## 1. What is Next.js?

**Next.js is a React framework for building modern full-stack web applications.**

React mainly helps us build the **frontend/UI**, while Next.js provides many additional features needed for production-ready applications.

Next.js is developed by **Vercel** and was first released as an open-source project on GitHub in **2016**.

### React vs Next.js

- **React → UI library**
- **Next.js → React framework**

React gives you tools for creating components and user interfaces.

Next.js gives you React plus features such as:

- File-based routing
- Server-side rendering
- Static site generation
- Dynamic routes
- API/backend functionality
- Server Components
- Image optimization
- Font optimization
- SEO features
- Middleware/proxy capabilities
- Caching and data fetching
- Production optimizations

### In simple words

> **React helps you build the frontend, while Next.js provides the complete structure and tools needed to build production-ready web applications.**

---

# 2. Why Next.js?

There are many reasons developers choose Next.js.

### 1. File-based routing

You do not need to manually configure every route.

You create folders and files, and Next.js creates routes from them.

### 2. Performance optimization

Next.js provides built-in optimizations such as:

- Image optimization
- Font optimization
- Code splitting
- Server rendering
- Caching
- Streaming

### 3. Built-in backend/API capabilities

You can create backend functionality inside the same Next.js project using **Route Handlers**.

### 4. SEO friendly

Next.js supports server rendering and provides metadata APIs, making it easier to build SEO-friendly websites.

### 5. Full-stack capabilities

You can work with frontend, server logic, APIs, and databases in one project.

### 6. Production-ready

Next.js provides many features that are useful when deploying real-world applications.

---

# 3. Who Uses Next.js?

Next.js is used by many companies and organizations, including companies such as:

- Netflix
- Twitch
- TikTok
- Nike
- Cloudflare

Technology stacks can vary across different parts of these companies, but Next.js is widely used for production websites and applications.

---

# 4. When Should You Choose Next.js?

Next.js is a good choice when your application needs:

- SEO
- Fast page loading
- Server-side rendering
- Static pages
- Dynamic pages
- Large applications
- Full-stack functionality
- Good performance
- Scalable architecture

### Common use cases

Next.js is particularly useful for:

- E-commerce websites
- Blogs
- Marketing websites
- Documentation websites
- News websites
- Dashboards
- SaaS applications
- Large web applications

The framework can scale from a simple landing page to large applications with many pages.

---

# 5. What Should You Learn Before Next.js?

Before learning Next.js, you should have a basic understanding of:

### HTML

You should know:

- Elements
- Forms
- Semantic HTML
- Attributes

### CSS

You should know:

- Flexbox
- Grid
- Responsive design
- Positioning
- Media queries

### JavaScript

You should understand:

- Variables
- Functions
- Arrays
- Objects
- `map()`
- `filter()`
- Promises
- `async/await`
- ES6 syntax

### React

You should know:

- Components
- Props
- State
- Hooks
- Events
- Conditional rendering
- Lists
- Forms

React Router is helpful to understand conceptually, but Next.js has its own routing system.

---

# 6. Create a Next.js Project

Use:

```bash
npx create-next-app@latest
```

The setup wizard will ask questions such as:

```text
Would you like to use TypeScript?
Would you like to use ESLint?
Would you like to use Tailwind CSS?
Would you like your code inside a src/ directory?
Would you like to use App Router?
```

For a beginner, **App Router** is recommended.

After creating the project:

```bash
cd project-name
```

Then run:

```bash
npm run dev
```

The development server normally runs at:

```text
http://localhost:3000
```

---

# 7. Important Next.js Commands

### Start development server

```bash
npm run dev
```

### Build the application

```bash
npm run build
```

This creates a production build.

### Start the production server

```bash
npm start
```

This starts the application using the production build.

### About `next lint`

Older Next.js versions commonly used:

```bash
next lint
```

Modern Next.js projects generally use ESLint directly through the project's ESLint configuration/scripts.

---

# 8. Basic Next.js App Router Structure

A simple project can look like:

```text
my-app/
│
├── app/
│   ├── layout.js
│   ├── page.js
│   ├── globals.css
│   │
│   ├── about/
│   │   └── page.js
│   │
│   └── contact/
│       └── page.js
│
├── public/
│
├── package.json
└── next.config.js
```

The important folder here is:

```text
app/
```

This is where the **App Router** works.

---

# 9. What is `page.js`?

`page.js` is a special Next.js file.

It represents a **route/page**.

Example:

```text
app/
└── page.js
```

creates:

```text
/
```

So:

```text
http://localhost:3000/
```

will show the content of `app/page.js`.

---

# 10. Why is `page.js` Important?

Suppose you create:

```text
app/
└── about/
```

Just creating the `about` folder does not create a page.

You need:

```text
app/
└── about/
    └── page.js
```

Now the URL becomes:

```text
/about
```

### Simple rule

```text
Folder + page.js = Route
```

Example:

```text
app/
├── page.js
├── about/
│   └── page.js
└── contact/
    └── page.js
```

Routes:

```text
/            → Home
/about       → About
/contact     → Contact
```

If you access a route without a valid page, you can get a **404 Not Found**.

---

# 11. What is `layout.js`?

`layout.js` is a special file used to create a **shared layout** around pages.

You can put common UI inside `layout.js`, such as:

- Navbar
- Footer
- Sidebar
- Common providers
- Common page structure

Example:

```jsx
export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        <Navbar />
        {children}
        <Footer />
      </body>
    </html>
  );
}
```

Here:

```jsx
{children}
```

represents the current page.

For example, when you visit `/about`:

```text
Navbar
   ↓
About Page
   ↓
Footer
```

### Important

The root `layout.js` is shared by the routes under that layout.

---

# 12. Nested Routes

A **nested route** means creating a route inside another route.

Example:

```text
app/
└── products/
    └── mobile/
        └── page.js
```

The URL becomes:

```text
/products/mobile
```

### Simple rule

```text
Folder
   ↓
URL segment
```

Nested folders create nested URL segments.

---

# 13. Nested Layouts

A **nested layout** means creating a `layout.js` inside a route folder.

Example:

```text
app/
├── layout.js
│
└── dashboard/
    ├── layout.js
    ├── page.js
    └── settings/
        └── page.js
```

Here:

```text
app/layout.js
```

can contain the main application layout.

And:

```text
dashboard/layout.js
```

can contain a layout specifically for dashboard pages.

For example:

```text
Main Navbar
────────────────────
Dashboard Sidebar
────────────────────
Dashboard Page
```

### Simple definition

> **Nested layout = a layout inside a route that is shared by that route and its child routes.**

---

# 14. Navigation in Next.js

In Next.js, use the `Link` component from:

```jsx
next/link
```

Example:

```jsx
import Link from "next/link";

export default function Navbar() {
  return (
    <nav>
      <Link href="/">Home</Link>
      <Link href="/about">About</Link>
      <Link href="/contact">Contact</Link>
    </nav>
  );
}
```

### Why use `Link`?

It provides client-side navigation and avoids unnecessary full-page browser reloads during normal Next.js navigation.

---

# 15. Navbar on All Pages

If you want your navbar to appear on all pages, put it inside the root `layout.js`.

Example:

```jsx
export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        <Navbar />

        {children}
      </body>
    </html>
  );
}
```

Now the navbar can appear on:

```text
Home
About
Contact
Products
```

---

# 16. Route Groups

Route groups are used to **organize routes without changing the URL**.

Create a route group by putting the folder name inside parentheses:

```text
(auth)
```

Example:

```text
app/
├── (auth)/
│   ├── login/
│   │   └── page.js
│   └── register/
│       └── page.js
│
└── (dashboard)/
    └── profile/
        └── page.js
```

The `(auth)` and `(dashboard)` folders are **not included in the URL**.

So:

```text
app/(auth)/login/page.js
```

becomes:

```text
/login
```

NOT:

```text
/auth/login
```

And:

```text
app/(dashboard)/profile/page.js
```

becomes:

```text
/profile
```

---

# 17. Why Use Route Groups?

Route groups are useful for:

### Organizing by feature

```text
(auth)
(dashboard)
(admin)
(user)
```

### Different layouts

You can give different route groups different layouts.

For example:

```text
(auth)
   ↓
Authentication Layout

(dashboard)
   ↓
Dashboard Layout
```

### Multiple root layouts

Route groups can also help organize applications that need different root layouts.

### Important

> **Route groups organize your project structure but do not appear in the final URL.**

---

# 18. Tailwind CSS in Next.js

When creating a new Next.js project, the setup wizard can ask:

```text
Would you like to use Tailwind CSS?
```

If you select **Yes**, Next.js configures the project for Tailwind.

You can also install Tailwind manually according to the current Tailwind CSS setup:

```bash
npm install tailwindcss @tailwindcss/postcss postcss
```

### Example

Instead of writing:

```css
.button {
  background: blue;
  padding: 10px;
  color: white;
}
```

you can write:

```jsx
<button className="bg-blue-500 px-4 py-2 text-white">
  Click
</button>
```

---

# 19. CSS in Next.js

Next.js supports several styling approaches.

## 1. CSS Modules

Example:

```text
Button.module.css
```

Then:

```jsx
import styles from "./Button.module.css";

<button className={styles.button}>
  Click
</button>
```

CSS Modules help prevent class-name conflicts.

---

## 2. Global CSS

Global CSS is useful for styles that should apply throughout the application.

Example:

```css
body {
  margin: 0;
}
```

Global CSS is commonly imported from the root layout.

---

## 3. External Stylesheets

Regular CSS files can also be used depending on where and how they are imported.

---

## 4. Tailwind CSS

Utility classes are used directly inside JSX:

```jsx
<div className="flex items-center justify-center">
  Hello
</div>
```

---

## 5. Sass

Install Sass:

```bash
npm install sass
```

Then you can use:

```text
styles.scss
```

or:

```text
Button.module.scss
```

---

## 6. CSS-in-JS

Libraries such as styled-components and Emotion can also be used, but their setup depends on the library and Next.js rendering model.

---

# 20. Image Component

Next.js provides a special image component:

```jsx
import Image from "next/image";
```

Example:

```jsx
<Image
  src="/profile.jpg"
  alt="Profile"
  width={500}
  height={500}
/>
```

### Why use `next/image`?

It provides image optimizations such as:

- Automatic image optimization
- Responsive image loading
- Lazy loading in appropriate situations
- Reduced layout shift when dimensions are known
- Modern image formats where supported
- Better performance

### Local images

Put images inside:

```text
public/
```

Example:

```text
public/
└── profile.jpg
```

Then:

```jsx
<Image
  src="/profile.jpg"
  alt="Profile"
  width={500}
  height={500}
/>
```

### External images

For remote images, configure the allowed remote image source in your Next.js configuration.

---

# 21. Fonts in Next.js

Next.js provides:

```text
next/font
```

for font optimization.

Example:

```jsx
import { Geist } from "next/font/google";

const geist = Geist({
  subsets: ["latin"],
});
```

Then:

```jsx
<body className={geist.className}>
  {children}
</body>
```

### Why use `next/font`?

It helps:

- Optimize font loading
- Reduce layout shift
- Improve performance
- Self-host supported Google Fonts

You can also use local fonts with:

```text
next/font/local
```

---

# 22. Server Components vs Client Components

This is one of the most important concepts in modern Next.js.

In the App Router, components are **Server Components by default**.

You do not need to write anything special to make a component a Server Component.

---

# 23. Server Components

A Server Component runs on the server.

Example:

```jsx
export default async function Page() {
  const response = await fetch("https://api.example.com/users");
  const users = await response.json();

  return (
    <div>
      {users.map((user) => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}
```

### Server Components are useful when:

- Fetching data from a database
- Fetching data from APIs
- Accessing server-side resources
- Using secrets/API keys safely on the server
- Reducing JavaScript sent to the browser
- Improving initial rendering
- Streaming content

---

# 24. Client Components

A Client Component is needed when you require browser-side interactivity.

At the top of the file, write:

```jsx
"use client";
```

Example:

```jsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      {count}
    </button>
  );
}
```

---

# 25. When Should You Use Client Components?

Use Client Components when you need:

### State

```jsx
useState()
```

### Event handlers

```jsx
onClick
onChange
onSubmit
```

### Browser APIs

For example:

```text
localStorage
window
document
```

### Client-side hooks

For example:

```jsx
useEffect()
useState()
useReducer()
```

---

# 26. Server vs Client — Easy Difference

| Server Component | Client Component |
|---|---|
| Default in App Router | Add `"use client"` |
| Runs on server | Runs on client/browser |
| Can be async | Component itself cannot be an async Client Component |
| Good for server-side data fetching | Good for interaction |
| Can safely use server resources | Can use browser APIs |
| Less JavaScript sent to browser | More JavaScript sent to browser |

### Easy rule

Ask:

> **Does this component need browser interaction?**

If **No** → Server Component is usually a good choice.

If **Yes** → Client Component.

---

# 27. Important Client Component Rule

A Client Component cannot itself be declared as an async component:

```jsx
"use client";

export default async function Page() {
}
```

Instead, you can use client-side data fetching approaches such as:

- `useEffect`
- React Query
- SWR
- Axios
- Other client-side data fetching libraries

---

# 28. Client Component Child Components

Suppose:

```text
Page
 ↓
ClientComponent
 ↓
ChildComponent
```

If a Client Component imports another component, that imported component becomes part of the client-side module graph.

However, `"use client"` creates a **client boundary**. It does not mean every file in your entire project automatically becomes a Client Component.

A Server Component can also be passed into a Client Component through supported patterns such as `children`.

For beginners, remember:

> **`"use client"` creates the boundary where client-side JavaScript is required.**

---

# 29. Dynamic Routes

Dynamic routes are used when you do not know the exact URL value beforehand.

For example:

```text
/products/1
/products/2
/products/3
```

Instead of manually creating a page for every product, create:

```text
app/
└── products/
    └── [id]/
        └── page.js
```

Here `[id]` is a **dynamic route segment**.

---

# 30. Dynamic Route Example

Folder:

```text
app/products/[id]/page.js
```

URL:

```text
/products/101
```

Inside the page:

```jsx
export default async function ProductPage({ params }) {
  const { id } = await params;

  return <h1>Product ID: {id}</h1>;
}
```

For:

```text
/products/101
```

you get:

```text
id = 101
```

For:

```text
/products/500
```

you get:

```text
id = 500
```

### Important

In current Next.js App Router versions, `params` is handled asynchronously in relevant server components, so:

```jsx
const { id } = await params;
```

is the modern pattern.

---

# 31. Why `[id]`?

Square brackets tell Next.js:

> **This is a dynamic segment.**

Examples:

```text
[id]
[slug]
[productId]
[username]
```

The name you choose becomes the parameter key.

For:

```text
[productId]
```

you can access:

```jsx
params.productId
```

---

# 32. Dynamic Routes in Client Components

If you need the route parameter inside a Client Component, use:

```jsx
"use client";

import { useParams } from "next/navigation";

export default function Product() {
  const params = useParams();

  return <h1>{params.id}</h1>;
}
```

Here:

```jsx
useParams()
```

gives access to dynamic route parameters.

### Important

You do not need React's `use()` just because the route is dynamic.

`use()` is a React API that can read resources such as promises or context. For URL route parameters in a Client Component, `useParams()` from `next/navigation` is generally the straightforward solution.

---

# 33. What are Search Params?

Search parameters are query parameters that come after `?` in a URL.

Example:

```text
/products?category=mobile&sort=price
```

Here:

```text
category=mobile
sort=price
```

are query parameters.

The part:

```text
?category=mobile&sort=price
```

is called the **query string**.

---

# 34. `searchParams` in Server Components

In an App Router page, you can access search parameters through page props.

Example:

```jsx
export default async function ProductsPage({ searchParams }) {
  const params = await searchParams;

  return (
    <div>
      Category: {params.category}
    </div>
  );
}
```

For:

```text
/products?category=mobile
```

you can get:

```text
mobile
```

---

# 35. Why Are Search Params Useful?

Search params are commonly used for:

### Filtering

```text
/products?category=mobile
```

### Sorting

```text
/products?sort=price
```

### Pagination

```text
/products?page=2
```

### Searching

```text
/products?search=iphone
```

### Multiple filters

```text
/products?category=mobile&sort=price&page=2
```

They are especially useful for e-commerce applications.

---

# 36. `useSearchParams()`

`useSearchParams()` is a Client Component hook from:

```jsx
next/navigation
```

Example:

```jsx
"use client";

import { useSearchParams } from "next/navigation";

export default function Search() {
  const searchParams = useSearchParams();

  const category = searchParams.get("category");

  return <p>Category: {category}</p>;
}
```

For:

```text
/products?category=mobile
```

the result is:

```text
mobile
```

### Important

`useSearchParams()` returns a **read-only URLSearchParams-like object**.

Read values using:

```jsx
searchParams.get("category")
```

---

# 37. `params` vs `searchParams`

This is very important.

### Dynamic route

URL:

```text
/products/101
```

Folder:

```text
products/[id]
```

Use:

```text
params
```

Result:

```text
id = 101
```

### Search parameter

URL:

```text
/products?id=101
```

Use:

```text
searchParams
```

Result:

```text
id = 101
```

### Easy way to remember

```text
/products/[id]
          ↑
       params
```

while:

```text
/products?id=101
         ↑
    searchParams
```

---

# 38. `params` vs `searchParams` Example

Suppose the URL is:

```text
/products/101?category=mobile&sort=price
```

Then:

```text
101
```

comes from:

```text
params
```

and:

```text
category=mobile
sort=price
```

comes from:

```text
searchParams
```

Visual:

```text
URL
│
├── /products/101
│       └── params
│
└── ?category=mobile&sort=price
        └── searchParams
```

---

# 39. Important Next.js Special Files

| File | Purpose |
|---|---|
| `page.js` | Creates a route/page |
| `layout.js` | Shared UI/layout |
| `loading.js` | Loading UI |
| `error.js` | Error UI |
| `not-found.js` | 404 UI |
| `route.js` | Backend Route Handler |

---

# 40. Important Next.js Routing Concepts

| Concept | Purpose |
|---|---|
| `[id]` | Dynamic route |
| `[...slug]` | Catch-all route |
| `[[...slug]]` | Optional catch-all route |
| `(group)` | Route group |
| `params` | Read dynamic route values |
| `searchParams` | Read query parameters |
| `Link` | Navigation |
| `useParams()` | Dynamic params in Client Components |
| `useSearchParams()` | Query params in Client Components |

---

# 41. Important Next.js Tools

| Feature | Purpose |
|---|---|
| `next/link` | Navigation |
| `next/image` | Optimized images |
| `next/font` | Optimized fonts |
| `next/navigation` | Navigation hooks |
| Route Handlers | Backend/API endpoints |
| Server Components | Server-side rendering/data |
| Client Components | Browser interaction |

---

# 42. Next.js Mental Model

The easiest way to understand Next.js is:

```text
                    Next.js
                       │
       ┌───────────────┼────────────────┐
       ↓               ↓                ↓
    Routing         Rendering        Full Stack
       │               │                │
   page.js        Server Component   Route Handler
   [id]           Client Component   Database
   (group)        SSR / SSG          Authentication
       │               │                │
       └───────────────┼────────────────┘
                       ↓
                Production App
```
