# Joan Marqueno Portfolio

Source code for my personal portfolio: [joanmarqueno.vercel.app](https://joanmarqueno.vercel.app)

This site presents my work as a software engineer in applied AI across the whole stack: frontend, APIs, Python services, own vision and classification models, on-premise research and Kubernetes deployment.

## Stack

- Astro
- Plain CSS with design tokens (`src/styles/global.css`)
- TypeScript
- Vercel

## What the site includes

- A hero that shows the profile as an annotated document with its extracted fields
- One row per layer of the stack, the document pipeline and six production cases
- Light and dark themes that follow the system, with a manual switch
- SEO improvements with canonical tags, sitemap, robots and structured data
- Project highlights including MysticMe and Kado Masajes

Add or update your CV source in `cv/cv-joan.json` and `cv/cv-joan.tex`, then rebuild:

```bash
cd cv && pdflatex cv-joan.tex && pdflatex cv-joan.tex && cp cv-joan.pdf ../public/cv-joan-marqueno.pdf
```

## Local development

```bash
npm install
npm run dev
```

## Available commands

| Command | Description |
| :-- | :-- |
| `npm run dev` | Start the local development server |
| `npm run build` | Build the production site |
| `npm run preview` | Preview the production build locally |

## Contact

- Portfolio: [joanmarqueno.vercel.app](https://joanmarqueno.vercel.app)
- LinkedIn: [linkedin.com/in/joanmarqueno](https://www.linkedin.com/in/joanmarqueno/)
- GitHub: [github.com/JoanMarqueno](https://github.com/JoanMarqueno)
- Email: [joan.marquenyo@gmail.com](mailto:joan.marquenyo@gmail.com)
