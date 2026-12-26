# Web Portfolio — Ahmad Qeis Ismail

Personal developer portfolio showcasing profile, skills, services, projects, CV, and an email-backed contact form (`/api/contact`).

## Tech Stack

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS 4
- Framer Motion 12
- Lucide React
- Nodemailer
- Docker and Docker Compose

## Environment Variables

For the contact form API route (`app/api/contact/route.ts`), configure:

- `SMTP_HOST`
- `SMTP_PORT`
- `SMTP_USER`
- `SMTP_PASS`
- `CONTACT_TO`

## Running Locally

```bash
npm install
npm run dev
```

Open `http://localhost:3000`. Available scripts:

- `npm run build`: build production bundle
- `npm start`: run production server
- `npm run lint`: run ESLint

### Docker Compose

Ensure the external Docker network `caddy_net` exists, then run:

```bash
docker compose up --build
```

## UI Animation Stack

This portfolio uses Next.js 16, React 19, Tailwind CSS 4, and Framer Motion 12.
Theme changes use animated CSS color tokens plus a circular reveal from the theme
button. Section depth uses scroll-linked, three-layer parallax transforms with a
reduced intensity on small screens. Both systems respect
`prefers-reduced-motion`.

Animation tuning lives in these locations:

- Theme duration/easing: `--theme-duration` and `--theme-ease` in
  `app/globals.css`; reveal timing in `components/ThemeToggle.tsx`.
- Shared section parallax intensity: transform ranges and the mobile multiplier
  in `components/ParallaxBackdrop.tsx`.
- Hero and project parallax intensity: transform ranges and the mobile
  multiplier in `components/HeroSection.tsx` and
  `components/ProjectsSection.tsx`.
