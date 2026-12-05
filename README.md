# Anchal Vatvani — Full Stack Developer Portfolio

Responsive one-page React SPA built with Vite, plain CSS, Framer Motion, and Lucide icons.

## Run locally
Requires Node.js 20.19+ or 22.12+ and npm.

```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
npm run preview
```

## Project section
The Projects section now contains four projects with the screenshots supplied for this update and links to their live websites:
- Hanuda Global — static corporate website
- Envoyer Technologies — static corporate website
- Shree Rudreshwar Seva Sanstha — dynamic trust website
- Vakaro POS — POS and inventory management product

Screenshots are stored in `public/projects/`. Replace them there if you want to update the visuals later.

## Customizing the portfolio
- Edit text, project descriptions, URLs, experience, and skills in `src/main.jsx`.
- Edit global typography, font sizes, colors, spacing, and responsive styles in `src/styles.css`.
- Project screenshot paths are defined in the `projects` array in `src/main.jsx`.

## Before publishing
- Confirm that each project feature list accurately reflects your contribution.
- Add GitHub/LinkedIn profile URLs if desired.
- Confirm experience dates and contact details.

Navigation uses section anchors (one-page SPA, no separate routes). Motion effects include scroll reveals, animated hero elements, and floating tech chips. Reduced-motion preferences are supported.
