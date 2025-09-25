# Bluepeak Digital — One‑Page Landing

A ready-to-deploy React + Vite + Tailwind landing page for Bluepeak Digital.

## Quick Start (Local Preview)

1. Install Node.js 18+ from https://nodejs.org/
2. Open a terminal in this folder.
3. Run:
   ```bash
   npm install
   npm run dev
   ```
4. Open the local URL printed in the terminal.

## Deploy to Vercel (Free URL)

1. Create a free account at https://vercel.com and install the Vercel CLI (optional).
2. Push this folder to a new GitHub repository (e.g., `bluepeakdigital-landing`).
3. In Vercel dashboard: **New Project** → **Import Git Repository** → pick your repo.
4. Framework preset: **Vite** (detected automatically), leave defaults, click **Deploy**.
5. You’ll get a public URL like `https://your-project.vercel.app`.
6. (Optional) In Vercel → **Settings → Domains** to connect a custom domain.

## Deploy to Netlify (Alternative)

1. Create a free account at https://www.netlify.com/.
2. **Add new site** → **Import from Git** → select your repo.
3. Build command: `npm run build`  —  Publish directory: `dist`
4. Click **Deploy** to get a public URL like `https://something.netlify.app`.

## Hook Up the Contact Form (Formspree)

1. Go to https://formspree.io/ and create a new form.
2. Replace the `<form>` element in `src/BluepeakLanding.jsx` with the Formspree embed version. Example:
   ```jsx
   <form action="https://formspree.io/f/xxxxxxx" method="POST" className="mt-10 grid grid-cols-1 gap-4">
     <input name="name" required placeholder="Name" className="..." />
     <input name="email" type="email" required placeholder="Email" className="..." />
     <input name="company" placeholder="Company / Instagram handle" className="..." />
     <textarea name="message" rows={5} placeholder="What do you want to achieve in the next 90 days?" className="..." />
     <button type="submit" className="...">Send</button>
   </form>
   ```

## Customization

- Colors and fonts are Tailwind classes in `src/BluepeakLanding.jsx`.
- Pricing and text are placeholders — edit freely.
- To add Arabic, duplicate text blocks or use conditional rendering for bilingual sections.

Happy launching!