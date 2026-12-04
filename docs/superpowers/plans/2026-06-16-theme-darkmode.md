# Thème Ambre & Dark/Light Mode — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Remplacer le thème violet/sombre fixe par une palette ambre chaude (Playfair Display + DM Sans + Fira Code) avec un toggle dark/light respectant `prefers-color-scheme`.

**Architecture:** Les couleurs dark/light sont définies via CSS custom properties (`:root` / `.dark`) dans `global.css`. Le toggle manipule la classe `dark` sur `<html>` et persiste le choix dans `localStorage`. Un script `is:inline` dans `<head>` s'exécute de façon synchrone avant le premier paint pour éviter tout flash de mauvais thème (FOUC).

**Tech Stack:** Astro 4, Tailwind CSS 3 (darkMode: 'class'), @tailwindcss/typography, CSS custom properties, localStorage

---

## File Map

| Fichier | Changement |
|---|---|
| `tailwind.config.mjs` | Palette accent ambre (300–600), font families (DM Sans / Playfair Display / Fira Code) |
| `src/styles/global.css` | CSS variables `:root` + `.dark`, styles `html` et `h1-h4`, transition |
| `src/layouts/BaseLayout.astro` | Script anti-FOUC `is:inline`, suppression `class="dark"` fixe, URL Google Fonts |
| `src/components/Nav.astro` | Bouton toggle (icônes SVG), remplacement classes `gray-*` → `var(--color-*)` |
| `src/components/Footer.astro` | Remplacement classes `gray-*` → `var(--color-*)` |
| `src/pages/index.astro` | Remplacement classes `gray-*` → `var(--color-*)` |
| `src/pages/experience.astro` | Remplacement classes `gray-*` → `var(--color-*)` |
| `src/components/ProjectCard.astro` | Remplacement classes `gray-*` → `var(--color-*)` |
| `src/components/BlogCard.astro` | Remplacement classes `gray-*` → `var(--color-*)` |
| `src/pages/blog/index.astro` | Remplacement classes `gray-*` → `var(--color-*)` |
| `src/pages/blog/[slug].astro` | prose `dark:prose-invert`, remplacement classes `gray-*` |
| `src/pages/contact.astro` | Remplacement classes `gray-*` → `var(--color-*)` |

**Règle de substitution globale :**

| Classe actuelle | Remplacée par |
|---|---|
| `bg-gray-950` | `bg-[var(--color-bg)]` |
| `bg-gray-900` | `bg-[var(--color-surface)]` |
| `bg-gray-800` | `bg-[var(--color-border)]` |
| `border-gray-800` | `border-[var(--color-border)]` |
| `border-gray-700` | `border-[var(--color-border)]` |
| `text-white` (headings/body) | `text-[var(--color-text)]` |
| `text-gray-100` | `text-[var(--color-text)]` |
| `text-gray-300` | `text-[var(--color-text)]` |
| `text-gray-400` | `text-[var(--color-text-muted)]` |
| `text-gray-500` | `text-[var(--color-text-muted)]` |
| `text-gray-600` | `text-[var(--color-text-muted)]` |
| `hover:text-gray-100` | `hover:text-[var(--color-text)]` |

**Exception :** `text-white` sur les boutons CTA (`bg-accent-600 text-white`) reste — c'est du blanc sur fond coloré, pas une couleur de thème.

---

### Task 1: tailwind.config.mjs — Palette ambre + fonts

**Files:**
- Modify: `tailwind.config.mjs`

- [ ] **Step 1: Remplacer le contenu de `tailwind.config.mjs`**

```javascript
import typography from '@tailwindcss/typography';

/** @type {import('tailwindcss').Config} */
export default {
  content: ['./src/**/*.{astro,html,js,jsx,md,mdx,svelte,ts,tsx,vue}'],
  darkMode: 'class',
  theme: {
    extend: {
      colors: {
        accent: {
          300: '#fcd34d',
          400: '#fbbf24',
          500: '#f59e0b',
          600: '#d97706',
        },
      },
      fontFamily: {
        sans: ['DM Sans', 'system-ui', 'sans-serif'],
        serif: ['Playfair Display', 'Georgia', 'serif'],
        mono: ['Fira Code', 'monospace'],
      },
    },
  },
  plugins: [typography],
};
```

- [ ] **Step 2: Vérifier**

```bash
./node_modules/.bin/astro check
```

Expected: `Found 0 errors.`

- [ ] **Step 3: Commit**

```bash
git add tailwind.config.mjs
git commit -m "feat(theme): amber accent palette and new font families"
```

---

### Task 2: src/styles/global.css — CSS variables + base styles

**Files:**
- Modify: `src/styles/global.css`

- [ ] **Step 1: Remplacer le contenu de `src/styles/global.css`**

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --color-bg: #fffbeb;
    --color-surface: #fef9ee;
    --color-border: #e8d5a3;
    --color-text: #1c1409;
    --color-text-muted: #78543a;
    --color-nav-bg: rgba(255, 251, 235, 0.9);
  }

  .dark {
    --color-bg: #1c1409;
    --color-surface: #2a1d0f;
    --color-border: #3d2b16;
    --color-text: #fef3c7;
    --color-text-muted: #d4a96a;
    --color-nav-bg: rgba(28, 20, 9, 0.9);
  }

  html {
    @apply scroll-smooth;
    background-color: var(--color-bg);
    color: var(--color-text);
    font-family: 'DM Sans', system-ui, sans-serif;
    transition: background-color 0.3s ease, color 0.3s ease;
  }

  h1, h2, h3, h4 {
    @apply font-bold tracking-tight;
    font-family: 'Playfair Display', Georgia, serif;
  }

  a {
    @apply transition-colors duration-200;
  }
}

@layer utilities {
  .section-container {
    @apply max-w-4xl mx-auto px-4 sm:px-6 py-16;
  }
}
```

- [ ] **Step 2: Vérifier**

```bash
./node_modules/.bin/astro check
```

Expected: `Found 0 errors.`

- [ ] **Step 3: Commit**

```bash
git add src/styles/global.css
git commit -m "feat(theme): CSS variables for light/dark palette"
```

---

### Task 3: src/layouts/BaseLayout.astro — Anti-FOUC + Google Fonts

**Files:**
- Modify: `src/layouts/BaseLayout.astro`

- [ ] **Step 1: Remplacer le contenu de `src/layouts/BaseLayout.astro`**

```astro
---
import Nav from '@/components/Nav.astro';
import Footer from '@/components/Footer.astro';
import '@/styles/global.css';

interface Props {
  title: string;
  description?: string;
}

const { title, description = 'Portfolio de Djiby Konate — Développeur Backend' } = Astro.props;
---

<!doctype html>
<html lang="fr">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content={description} />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <title>{title} | Djiby Konate</title>
    <script is:inline>
      (function () {
        const stored = localStorage.getItem('theme');
        const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
        if (stored === 'dark' || (!stored && prefersDark)) {
          document.documentElement.classList.add('dark');
        }
      })();
    </script>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=DM+Sans:opsz,wght@9..40,400;9..40,500&family=Fira+Code:wght@400;700&display=swap" rel="stylesheet" />
  </head>
  <body class="min-h-screen flex flex-col">
    <Nav />
    <main class="flex-1">
      <slot />
    </main>
    <Footer />
  </body>
</html>
```

**Changements clés :**
- `<html lang="fr">` — suppression de `class="dark"` fixe
- `<script is:inline>` — exécution synchrone avant le premier paint (anti-FOUC). `is:inline` empêche Astro de bundler/différer ce script.
- Nouveau lien Google Fonts : Playfair Display 600+700, DM Sans (optical size 9-40), Fira Code 400+700

- [ ] **Step 2: Vérifier le build**

```bash
./node_modules/.bin/astro build
```

Expected: 6 pages built, 0 errors.

- [ ] **Step 3: Commit**

```bash
git add src/layouts/BaseLayout.astro
git commit -m "feat(theme): anti-FOUC script and updated Google Fonts"
```

---

### Task 4: src/components/Nav.astro — Toggle dark/light + couleurs chaudes

**Files:**
- Modify: `src/components/Nav.astro`

- [ ] **Step 1: Remplacer le contenu de `src/components/Nav.astro`**

```astro
---
const navLinks = [
  { href: '/', label: 'Accueil' },
  { href: '/experience', label: 'Expériences' },
  { href: '/projects', label: 'Projets' },
  { href: '/blog', label: 'Blog' },
  { href: '/contact', label: 'Contact' },
];

const currentPath = Astro.url.pathname;
---

<nav
  class="sticky top-0 z-50 backdrop-blur border-b"
  style="background-color: var(--color-nav-bg); border-color: var(--color-border);"
>
  <div class="max-w-4xl mx-auto px-4 sm:px-6 flex items-center justify-between h-16">
    <a href="/" class="font-mono text-accent-500 font-bold text-lg hover:text-accent-400">
      djiby.dev
    </a>

    <ul class="hidden md:flex items-center gap-6">
      {navLinks.map(({ href, label }) => (
        <li>
          <a
            href={href}
            class:list={[
              'text-sm font-medium transition-colors',
              currentPath === href ? 'text-accent-500' : 'hover:text-accent-400',
            ]}
            style={currentPath !== href ? 'color: var(--color-text-muted)' : ''}
          >
            {label}
          </a>
        </li>
      ))}
    </ul>

    <div class="flex items-center gap-2">
      <button
        id="theme-toggle"
        class="p-2 rounded-lg transition-colors"
        style="color: var(--color-text-muted);"
        aria-label="Passer en mode clair"
      >
        <svg id="icon-sun" xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 hidden" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364-6.364l-.707.707M6.343 17.657l-.707.707M18.364 17.657l-.707-.707M6.343 6.343l-.707-.707M12 8a4 4 0 100 8 4 4 0 000-8z" />
        </svg>
        <svg id="icon-moon" xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M21 12.79A9 9 0 1111.21 3a7 7 0 009.79 9.79z" />
        </svg>
      </button>

      <button
        id="menu-toggle"
        class="md:hidden transition-colors"
        style="color: var(--color-text-muted);"
        aria-label="Menu"
      >
        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
        </svg>
      </button>
    </div>
  </div>

  <div
    id="mobile-menu"
    class="hidden md:hidden border-t px-4 py-4"
    style="background-color: var(--color-bg); border-color: var(--color-border);"
  >
    <ul class="flex flex-col gap-4">
      {navLinks.map(({ href, label }) => (
        <li>
          <a
            href={href}
            class:list={[
              'text-sm font-medium',
              currentPath === href ? 'text-accent-500' : '',
            ]}
            style={currentPath !== href ? 'color: var(--color-text)' : ''}
          >
            {label}
          </a>
        </li>
      ))}
    </ul>
  </div>
</nav>

<script>
  // Mobile menu
  const menuToggle = document.getElementById('menu-toggle');
  const mobileMenu = document.getElementById('mobile-menu');
  menuToggle?.addEventListener('click', () => mobileMenu?.classList.toggle('hidden'));

  // Theme toggle
  const themeToggle = document.getElementById('theme-toggle');
  const iconSun = document.getElementById('icon-sun');
  const iconMoon = document.getElementById('icon-moon');
  const html = document.documentElement;

  function updateIcons() {
    const isDark = html.classList.contains('dark');
    iconSun?.classList.toggle('hidden', !isDark);
    iconMoon?.classList.toggle('hidden', isDark);
    if (themeToggle) {
      themeToggle.setAttribute('aria-label', isDark ? 'Passer en mode clair' : 'Passer en mode sombre');
    }
  }

  updateIcons();

  themeToggle?.addEventListener('click', () => {
    const isDark = html.classList.contains('dark');
    html.classList.toggle('dark', !isDark);
    localStorage.setItem('theme', isDark ? 'light' : 'dark');
    updateIcons();
  });
</script>
```

- [ ] **Step 2: Vérifier le build**

```bash
./node_modules/.bin/astro build
```

Expected: 6 pages built, 0 errors.

- [ ] **Step 3: Commit**

```bash
git add src/components/Nav.astro
git commit -m "feat(theme): dark/light toggle in nav with sun/moon icons"
```

---

### Task 5: src/components/Footer.astro — Couleurs chaudes

**Files:**
- Modify: `src/components/Footer.astro`

- [ ] **Step 1: Remplacer le contenu de `src/components/Footer.astro`**

```astro
---
const year = new Date().getFullYear();
const socials = [
  { href: 'https://github.com/djibykonate', label: 'GitHub' },
  { href: 'https://linkedin.com/in/djibykonate', label: 'LinkedIn' },
];
---

<footer class="py-8 mt-16 border-t" style="border-color: var(--color-border);">
  <div class="max-w-4xl mx-auto px-4 sm:px-6 flex flex-col sm:flex-row items-center justify-between gap-4">
    <p class="text-sm" style="color: var(--color-text-muted);">© {year} Djiby Konate</p>
    <div class="flex gap-4">
      {socials.map(({ href, label }) => (
        <a
          href={href}
          target="_blank"
          rel="noopener noreferrer"
          class="text-sm transition-colors hover:text-accent-500"
          style="color: var(--color-text-muted);"
        >
          {label}
        </a>
      ))}
    </div>
  </div>
</footer>
```

- [ ] **Step 2: Vérifier le build**

```bash
./node_modules/.bin/astro build
```

Expected: 6 pages built, 0 errors.

- [ ] **Step 3: Commit**

```bash
git add src/components/Footer.astro
git commit -m "feat(theme): update footer to warm CSS variables"
```

---

### Task 6: src/pages/index.astro + src/pages/experience.astro

**Files:**
- Modify: `src/pages/index.astro`
- Modify: `src/pages/experience.astro`

- [ ] **Step 1: Remplacer `src/pages/index.astro`**

```astro
---
import BaseLayout from '@/layouts/BaseLayout.astro';
---

<BaseLayout title="Accueil" description="Djiby Konate — Développeur Backend">
  <section class="section-container flex flex-col justify-center min-h-[calc(100vh-4rem)]">
    <p class="font-mono text-accent-500 text-sm mb-4 tracking-widest uppercase">Bonjour, je suis</p>
    <h1 class="text-5xl sm:text-7xl font-bold mb-4 leading-tight" style="color: var(--color-text);">
      Djiby<br /><span class="text-accent-500">Konate</span>
    </h1>
    <p class="text-xl sm:text-2xl mb-6 max-w-xl" style="color: var(--color-text-muted);">
      Développeur Backend — je construis des systèmes robustes, rapides et maintenables.
    </p>
    <p class="max-w-2xl mb-10 leading-relaxed" style="color: var(--color-text-muted);">
      Passionné par les architectures distribuées, les APIs performantes et les outils CLI.
      J'écris aussi sur mon blog pour partager ce que j'apprends.
    </p>
    <div class="flex flex-wrap gap-4">
      <a
        href="/projects"
        class="px-6 py-3 bg-accent-600 hover:bg-accent-500 text-white font-medium rounded-lg transition-colors"
      >
        Voir mes projets
      </a>
      <a
        href="/blog"
        class="px-6 py-3 border font-medium rounded-lg transition-colors hover:text-accent-500 hover:border-accent-500"
        style="border-color: var(--color-border); color: var(--color-text-muted);"
      >
        Lire le blog
      </a>
    </div>
    <div class="flex gap-4 mt-12">
      <a
        href="https://github.com/djibykonate"
        target="_blank"
        rel="noopener noreferrer"
        class="hover:text-accent-500 transition-colors text-sm font-mono"
        style="color: var(--color-text-muted);"
      >
        GitHub ↗
      </a>
      <a
        href="https://linkedin.com/in/djibykonate"
        target="_blank"
        rel="noopener noreferrer"
        class="hover:text-accent-500 transition-colors text-sm font-mono"
        style="color: var(--color-text-muted);"
      >
        LinkedIn ↗
      </a>
      <a
        href="/contact"
        class="hover:text-accent-500 transition-colors text-sm font-mono"
        style="color: var(--color-text-muted);"
      >
        Contact ↗
      </a>
    </div>
  </section>
</BaseLayout>
```

- [ ] **Step 2: Remplacer `src/pages/experience.astro`**

```astro
---
import BaseLayout from '@/layouts/BaseLayout.astro';
import { experiences } from '@/data/experiences';
---

<BaseLayout title="Expériences" description="Mon parcours professionnel">
  <section class="section-container">
    <h1 class="text-4xl font-bold mb-2" style="color: var(--color-text);">Expériences</h1>
    <p class="mb-12" style="color: var(--color-text-muted);">Mon parcours professionnel.</p>

    <div class="relative">
      <div class="absolute left-3 top-0 bottom-0 w-px hidden sm:block" style="background-color: var(--color-border);"></div>

      <div class="flex flex-col gap-10">
        {experiences.map((exp) => (
          <div class="sm:pl-10 relative">
            <div
              class="absolute left-0 top-1.5 w-7 h-7 rounded-full border-2 border-accent-500 hidden sm:flex items-center justify-center"
              style="background-color: var(--color-bg);"
            >
              <div class="w-2 h-2 rounded-full bg-accent-400"></div>
            </div>
            <div
              class="border rounded-xl p-6 hover:border-accent-500/30 transition-colors"
              style="background-color: var(--color-surface); border-color: var(--color-border);"
            >
              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
                <div>
                  <h2 class="text-lg font-semibold" style="color: var(--color-text);">{exp.title}</h2>
                  <p class="text-accent-500 font-mono text-sm">{exp.company}</p>
                </div>
                <span
                  class="text-xs font-mono px-3 py-1 rounded-full shrink-0"
                  style="color: var(--color-text-muted); background-color: var(--color-border);"
                >
                  {exp.period}
                </span>
              </div>
              <p class="text-sm leading-relaxed mb-4" style="color: var(--color-text-muted);">{exp.description}</p>
              <div class="flex flex-wrap gap-2">
                {exp.tags.map((tag) => (
                  <span class="text-xs font-mono bg-accent-600/20 text-accent-600 dark:text-accent-300 px-2 py-0.5 rounded">
                    {tag}
                  </span>
                ))}
              </div>
            </div>
          </div>
        ))}
      </div>
    </div>
  </section>
</BaseLayout>
```

- [ ] **Step 3: Vérifier le build**

```bash
./node_modules/.bin/astro build
```

Expected: 6 pages built, 0 errors.

- [ ] **Step 4: Commit**

```bash
git add src/pages/index.astro src/pages/experience.astro
git commit -m "feat(theme): update home and experience pages to warm palette"
```

---

### Task 7: ProjectCard.astro + BlogCard.astro + blog/index.astro

**Files:**
- Modify: `src/components/ProjectCard.astro`
- Modify: `src/components/BlogCard.astro`
- Modify: `src/pages/blog/index.astro`

- [ ] **Step 1: Remplacer `src/components/ProjectCard.astro`**

```astro
---
import type { Project } from '@/data/projects';

interface Props {
  project: Project;
}

const { project } = Astro.props;
---

<article
  class="border rounded-xl p-6 flex flex-col gap-4 hover:border-accent-500/40 transition-colors group"
  style="background-color: var(--color-surface); border-color: var(--color-border);"
>
  <div class="flex items-start justify-between gap-4">
    <h2
      class="text-lg font-semibold group-hover:text-accent-500 transition-colors"
      style="color: var(--color-text);"
    >
      {project.name}
    </h2>
    <div class="flex gap-3 shrink-0">
      {project.github && (
        <a
          href={project.github}
          target="_blank"
          rel="noopener noreferrer"
          class="hover:text-accent-500 transition-colors text-xs font-mono"
          style="color: var(--color-text-muted);"
          aria-label={`Code source de ${project.name}`}
        >
          GitHub ↗
        </a>
      )}
      {project.demo && (
        <a
          href={project.demo}
          target="_blank"
          rel="noopener noreferrer"
          class="hover:text-accent-500 transition-colors text-xs font-mono"
          style="color: var(--color-text-muted);"
          aria-label={`Démo de ${project.name}`}
        >
          Démo ↗
        </a>
      )}
    </div>
  </div>
  <p class="text-sm leading-relaxed flex-1" style="color: var(--color-text-muted);">{project.description}</p>
  <div class="flex flex-wrap gap-2">
    {project.stack.map((tech) => (
      <span
        class="text-xs font-mono px-2 py-0.5 rounded"
        style="background-color: var(--color-border); color: var(--color-text-muted);"
      >
        {tech}
      </span>
    ))}
  </div>
</article>
```

- [ ] **Step 2: Remplacer `src/components/BlogCard.astro`**

```astro
---
interface Props {
  title: string;
  description: string;
  date: Date;
  tags: string[];
  slug: string;
}

const { title, description, date, tags, slug } = Astro.props;

const formattedDate = date.toLocaleDateString('fr-FR', {
  year: 'numeric',
  month: 'long',
  day: 'numeric',
});
---

<article class="border-b py-6 group" style="border-color: var(--color-border);">
  <div class="flex flex-col gap-2">
    <div class="flex items-center gap-3 text-xs font-mono" style="color: var(--color-text-muted);">
      <time datetime={date.toISOString()}>{formattedDate}</time>
      <span>·</span>
      <div class="flex gap-2 flex-wrap">
        {tags.map((tag) => (
          <span class="bg-accent-600/20 text-accent-600 dark:text-accent-300 px-2 py-0.5 rounded">{tag}</span>
        ))}
      </div>
    </div>
    <a href={`/blog/${slug}`}>
      <h2
        class="text-xl font-semibold group-hover:text-accent-500 transition-colors"
        style="color: var(--color-text);"
      >
        {title}
      </h2>
    </a>
    <p class="text-sm leading-relaxed" style="color: var(--color-text-muted);">{description}</p>
    <a
      href={`/blog/${slug}`}
      class="text-accent-500 hover:text-accent-400 text-sm font-mono transition-colors self-start mt-1"
    >
      Lire la suite →
    </a>
  </div>
</article>
```

- [ ] **Step 3: Remplacer `src/pages/blog/index.astro`**

```astro
---
import BaseLayout from '@/layouts/BaseLayout.astro';
import BlogCard from '@/components/BlogCard.astro';
import { getCollection } from 'astro:content';

const allPosts = await getCollection('blog');
const posts = allPosts.sort((a, b) => b.data.date.valueOf() - a.data.date.valueOf());

const allTags = [...new Set(posts.flatMap((p) => p.data.tags))].sort();

const selectedTag = Astro.url.searchParams.get('tag');
const filtered = selectedTag ? posts.filter((p) => p.data.tags.includes(selectedTag)) : posts;
---

<BaseLayout title="Blog" description="Articles sur le développement backend">
  <section class="section-container">
    <h1 class="text-4xl font-bold mb-2" style="color: var(--color-text);">Blog</h1>
    <p class="mb-8" style="color: var(--color-text-muted);">Notes et articles sur le développement backend.</p>

    <div class="flex flex-wrap gap-2 mb-10">
      <a
        href="/blog"
        class:list={[
          'text-xs font-mono px-3 py-1 rounded-full border transition-colors',
          !selectedTag
            ? 'border-accent-500 text-accent-500 bg-accent-600/10'
            : 'hover:border-accent-500/50',
        ]}
        style={selectedTag ? 'border-color: var(--color-border); color: var(--color-text-muted);' : ''}
      >
        Tous
      </a>
      {allTags.map((tag) => (
        <a
          href={`/blog?tag=${tag}`}
          class:list={[
            'text-xs font-mono px-3 py-1 rounded-full border transition-colors',
            selectedTag === tag
              ? 'border-accent-500 text-accent-500 bg-accent-600/10'
              : 'hover:border-accent-500/50',
          ]}
          style={selectedTag !== tag ? 'border-color: var(--color-border); color: var(--color-text-muted);' : ''}
        >
          {tag}
        </a>
      ))}
    </div>

    <div>
      {filtered.map((post) => (
        <BlogCard
          title={post.data.title}
          description={post.data.description}
          date={post.data.date}
          tags={post.data.tags}
          slug={post.slug}
        />
      ))}
      {filtered.length === 0 && (
        <p class="text-sm" style="color: var(--color-text-muted);">Aucun article pour ce tag.</p>
      )}
    </div>
  </section>
</BaseLayout>
```

- [ ] **Step 4: Vérifier le build**

```bash
./node_modules/.bin/astro build
```

Expected: 6 pages built, 0 errors.

- [ ] **Step 5: Commit**

```bash
git add src/components/ProjectCard.astro src/components/BlogCard.astro src/pages/blog/index.astro
git commit -m "feat(theme): update card components and blog list to warm palette"
```

---

### Task 8: blog/[slug].astro + contact.astro

**Files:**
- Modify: `src/pages/blog/[slug].astro`
- Modify: `src/pages/contact.astro`

- [ ] **Step 1: Remplacer `src/pages/blog/[slug].astro`**

```astro
---
import BaseLayout from '@/layouts/BaseLayout.astro';
import { getCollection } from 'astro:content';
import { readingTime } from '@/utils/readingTime';

export async function getStaticPaths() {
  const posts = await getCollection('blog');
  return posts.map((post) => ({
    params: { slug: post.slug },
    props: { post },
  }));
}

const { post } = Astro.props;
const { Content, headings } = await post.render();

const minutes = readingTime(post.body);
const formattedDate = post.data.date.toLocaleDateString('fr-FR', {
  year: 'numeric',
  month: 'long',
  day: 'numeric',
});
---

<BaseLayout title={post.data.title} description={post.data.description}>
  <article class="section-container">
    <header class="mb-10">
      <div class="flex flex-wrap gap-2 mb-4">
        {post.data.tags.map((tag) => (
          <a
            href={`/blog?tag=${tag}`}
            class="text-xs font-mono bg-accent-600/20 text-accent-600 dark:text-accent-300 px-2 py-0.5 rounded hover:bg-accent-600/40 transition-colors"
          >
            {tag}
          </a>
        ))}
      </div>
      <h1 class="text-4xl sm:text-5xl font-bold mb-4 leading-tight" style="color: var(--color-text);">
        {post.data.title}
      </h1>
      <div class="flex items-center gap-4 text-sm font-mono" style="color: var(--color-text-muted);">
        <time datetime={post.data.date.toISOString()}>{formattedDate}</time>
        <span>·</span>
        <span>{minutes} min de lecture</span>
      </div>
    </header>

    {headings.length > 0 && (
      <aside
        class="border rounded-xl p-5 mb-10"
        style="background-color: var(--color-surface); border-color: var(--color-border);"
      >
        <p class="text-xs font-mono uppercase tracking-widest mb-3" style="color: var(--color-text-muted);">
          Table des matières
        </p>
        <ul class="flex flex-col gap-2">
          {headings.map((h) => (
            <li style={`padding-left: ${(h.depth - 2) * 12}px`}>
              <a
                href={`#${h.slug}`}
                class="text-sm hover:text-accent-500 transition-colors"
                style="color: var(--color-text-muted);"
              >
                {h.text}
              </a>
            </li>
          ))}
        </ul>
      </aside>
    )}

    <div class="prose prose-stone dark:prose-invert max-w-none
      prose-headings:font-serif prose-headings:font-bold
      prose-a:text-accent-600 dark:prose-a:text-accent-400
      prose-a:no-underline hover:prose-a:underline
      prose-code:bg-[var(--color-surface)] prose-code:px-1 prose-code:rounded prose-code:text-sm
      prose-pre:bg-[var(--color-surface)] prose-pre:border prose-pre:border-[var(--color-border)]">
      <Content />
    </div>

    <div class="mt-12 pt-8 border-t" style="border-color: var(--color-border);">
      <a href="/blog" class="text-accent-500 hover:text-accent-400 font-mono text-sm transition-colors">
        ← Retour au blog
      </a>
    </div>
  </article>
</BaseLayout>
```

**Note :** `prose-stone` applique des couleurs de texte chaudes en light mode. `dark:prose-invert` inverse pour le dark mode. `prose-headings:font-serif` utilise la font Playfair Display définie dans `tailwind.config.mjs`.

- [ ] **Step 2: Remplacer `src/pages/contact.astro`**

```astro
---
import BaseLayout from '@/layouts/BaseLayout.astro';
---

<BaseLayout title="Contact" description="Me contacter">
  <section class="section-container max-w-2xl">
    <h1 class="text-4xl font-bold mb-2" style="color: var(--color-text);">Contact</h1>
    <p class="mb-10" style="color: var(--color-text-muted);">Une question, une opportunité ? Écris-moi.</p>

    <form
      action="https://formspree.io/f/YOUR_FORMSPREE_ID"
      method="POST"
      class="flex flex-col gap-6"
    >
      <div class="flex flex-col gap-2">
        <label for="name" class="text-sm font-medium" style="color: var(--color-text);">Nom</label>
        <input
          type="text"
          id="name"
          name="name"
          required
          class="border rounded-lg px-4 py-3 text-sm focus:outline-none focus:border-accent-500 transition-colors"
          style="background-color: var(--color-surface); border-color: var(--color-border); color: var(--color-text);"
          placeholder="Ton prénom"
        />
      </div>

      <div class="flex flex-col gap-2">
        <label for="email" class="text-sm font-medium" style="color: var(--color-text);">Email</label>
        <input
          type="email"
          id="email"
          name="email"
          required
          class="border rounded-lg px-4 py-3 text-sm focus:outline-none focus:border-accent-500 transition-colors"
          style="background-color: var(--color-surface); border-color: var(--color-border); color: var(--color-text);"
          placeholder="ton@email.com"
        />
      </div>

      <div class="flex flex-col gap-2">
        <label for="message" class="text-sm font-medium" style="color: var(--color-text);">Message</label>
        <textarea
          id="message"
          name="message"
          required
          rows="6"
          class="border rounded-lg px-4 py-3 text-sm focus:outline-none focus:border-accent-500 transition-colors resize-none"
          style="background-color: var(--color-surface); border-color: var(--color-border); color: var(--color-text);"
          placeholder="Ton message..."
        ></textarea>
      </div>

      <button
        type="submit"
        class="self-start px-8 py-3 bg-accent-600 hover:bg-accent-500 text-white font-medium rounded-lg transition-colors"
      >
        Envoyer →
      </button>
    </form>

    <div class="mt-12 pt-8 border-t" style="border-color: var(--color-border);">
      <p class="text-sm" style="color: var(--color-text-muted);">
        Tu peux aussi me trouver sur
        <a href="https://github.com/djibykonate" target="_blank" rel="noopener noreferrer"
          class="text-accent-500 hover:text-accent-400 transition-colors"> GitHub</a>
        ou
        <a href="https://linkedin.com/in/djibykonate" target="_blank" rel="noopener noreferrer"
          class="text-accent-400 hover:text-accent-400 transition-colors"> LinkedIn</a>.
      </p>
    </div>
  </section>
</BaseLayout>
```

- [ ] **Step 3: Vérifier le build complet**

```bash
npm run build
```

Expected: `astro check` → 0 erreurs TypeScript. `astro build` → 6 pages built, 0 errors.

- [ ] **Step 4: Commit**

```bash
git add "src/pages/blog/[slug].astro" src/pages/contact.astro
git commit -m "feat(theme): update blog post and contact pages to warm palette"
```

---

### Task 9: Vérification finale

**Files:** aucun

- [ ] **Step 1: Lancer le serveur de développement**

```bash
npm run dev
```

- [ ] **Step 2: Vérifier manuellement dans le navigateur**

Ouvre http://localhost:4321 et vérifie :

1. **Thème système** — si ton OS est en dark mode, le site doit démarrer en dark (fond brun `#1c1409`). Si en light mode, fond crème `#fffbeb`.
2. **Toggle** — cliquer l'icône lune/soleil dans la nav bascule le thème. L'icône change.
3. **Persistance** — après le toggle, recharger la page conserve le thème choisi.
4. **Toutes les pages** — naviguer sur `/experience`, `/projects`, `/blog`, `/blog/premier-article`, `/contact` : aucune couleur grise résiduelle, fond et textes cohérents.
5. **Fonts** — les titres utilisent Playfair Display (serif), le corps DM Sans, le code Fira Code.

- [ ] **Step 3: Build de production final**

```bash
npm run build && npm run preview
```

Expected: 6 pages buildées, 0 erreurs, preview clean.

- [ ] **Step 4: Commit de fin si ajustements**

Si des corrections mineures ont été faites :

```bash
git add -p
git commit -m "fix(theme): visual adjustments after manual review"
```
