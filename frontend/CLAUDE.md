# CLAUDE.md - Kyyros Frontend

## PROJECT

- **Summary:** a video platform where comments live at exact moments on the video's timeline, like SoundCloud comments but for video.
- **Core idea:** Kyyros is about the moment, not just the video. When a design choice is unclear, pick the option that makes moments easier to see, reach, or react to.
- **Audience:** gamers reviewing plays and misplays, and fans of music videos and live performances for now
- **Aesthetic direction:** dark, quiet, and precise. Sharp corners, a visible grey grid, and brand color only where something is happening. It should never look like YouTube.

## STACK
 
- Next.js (App Router) + TypeScript + Tailwind CSS
- Images via `next/image`
- Hosting: Vercel
- Package manager: npm

## COMMANDS
- Dev: npm run dev
- Lint: npm run lint
- Typecheck: npx tsc --noEmit
- Build: npm run build

## HOW TO WORK WITH ME

1. **Design first.** Before writing any UI code, read `docs/DESIGN.md`. State the aesthetic directino in one sentence before you start.
2. **Plan, then build.** For anything bigger than one component, propose ashort plan (files to touch, components to create) and wait for my approval
3. **One page or piece at a time.** Finish it, then stop so I can review it in the browser
4. **Use the tokens.** Colors, spacing, radii and type sizes come from the Tailwind theme. No hard-coded hex values or arbitrary `[13px]` values in components
5. **Reuse before creating.** Check `components/` before making a new component
6. **When done with a task:** run build + lint + typecheck, then summarize what changed and anything I should check visually

## DESIGN RULES

- Nothing is rounded: no `rounded-*` classes, including avatars, buttons, inputs, and markers
- Brand color means a comment, a hover or focus state, or a primary action. Never decoration. An accent.
- Anything shown on hover also works with keyboard focus
- No Inter, Roboto, Arial or Lato
- No carousels
- No purple/blue gradients, glassmorphism, neon glows, or emoji icons

## GOTCHAS

- media-chrome elements hydrate late
- Dont call `setState` synchronously inside a `useEffect` body
- 0 is a valid timestamp so no need to compare like `=== null`

## QUALITY BAR

- Mobile first; check 360, 768, 1280, 1440 px
- Lighthouse mobile: 95+ for accessibility, best practices, and SEO. Performance 90+ on the home page. On the watch page, don't make the current score worse
- WCAG 2.2 AA: contrast per DESIGN.md, visible focus rings, 44 px tap targets, 
  `header` / `nav` / `main` / `footer` landmarks
  alt text describing images, labels on inputs

## DONT

- Never push, force-push, rebase, merge or reset
- Don't add dependencies without asking
- Don't touch `.env*` files or commit secrets
- Don't use `any`, `// @ts-ignore`, or disable lint rules to make errors go away
- This is a monorepo and this lives in frontend/. Do not touch backend unless we are working on an end-to-end feature.