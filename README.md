# SHREE GOR — Personal Portfolio

A responsive white editorial-style portfolio built with React, TypeScript, Tailwind CSS, Framer Motion and Three.js.

## Run locally

```bash
npm install
npm run dev
```

Create a production build with `npm run build`.

## Personalise before publishing

1. Replace the three internship placeholder cards in `src/App.tsx` with verified company names, roles, durations and real summaries.
2. Confirm the university name and exact degree. The current copy intentionally flags the supplied Oxford/B.Tech combination for confirmation: Oxford's official undergraduate course listings do not list a B.Tech in AI & Data Science. Its Computer Science undergraduate degree is listed as a BA or MCompSci, with a three- or four-year duration.
3. Add the real LinkedIn profile URL. The design intentionally does not create a guessed link.
4. Confirm the Instagram and GitHub handles resolve to the intended public profiles.
5. Replace the remote Unsplash images with personally licensed/owned photographs before production if required. Images load from Unsplash and include an error fallback.
6. Confirm the exact wording of the Apple employment experience and permission to name the employer. No Apple logo is used.

## Notes

- The bottom-right Burj Khalifa is a small, procedurally modelled Three.js tower (not an externally sourced 3D asset).
- Its contact panel opens in-page and includes the requested slogan and contact routes.
- The LinkedIn row remains visibly marked until a verified profile URL is provided.
- No certifications, proficiency ratings, internship companies or achievements have been invented.
