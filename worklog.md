# IRON & OAK — Barbershop Website · Worklog

---
Task ID: 11 (cron round — full rebuild after environment reset)
Agent: main (orchestrator)
Task: The project environment was completely reset (no source, no node_modules, no worklog). Rebuild the entire IRON & OAK barbershop site from scratch — Next.js 16, Tailwind v4, loft-industrial aesthetic, all sections, APIs, and Prisma models.

Work Log:
- Discovered the project was wiped: only `.env`, `.git` (initial commit), `download/README.md`, `skills/`, and `upload/` remained. No package.json, no source, no dev server.
- Created `package.json` with all dependencies (Next.js 16, React 19, Tailwind v4, Prisma, Radix UI, z-ai-web-dev-sdk).
- Installed deps via `bun install` (427 packages).
- Created config files: `tsconfig.json` (with `@/*` path alias), `next.config.ts`, `postcss.config.mjs`, `eslint.config.mjs` (minimal — eslint-config-next@16 has a compat issue with @eslint/eslintrc, so using plain rules).
- Created Prisma schema with 3 models: `BookingRequest`, `Review`, `Subscriber`. Pushed to SQLite via `bun run db:push`.
- Created `src/lib/db.ts` with direct generated-client import (bypasses Turbopack cache) + versioned globalThis singleton.
- Created `src/lib/utils.ts` with `cn()` helper.
- Built the loft-industrial design system in `src/app/globals.css`:
  - Brand palette in a separate `@theme` block (ink, rust, brass, cream, ash colors with utilities).
  - Custom component classes in `@layer components`: `.btn-rust`, `.btn-outline`, `.card-industrial` (corner-clip), `.heading-xl` (Anton), `.eyebrow`, `.bg-concrete`, `.bg-brick`, `.grain-overlay`, `.reveal` (scroll-in), `.marquee`, `.bulb-dot`, `.ken-burns`, `.page-enter`, industrial `select` arrow.
  - `:focus-visible` ring, reduced-motion support.
- Created `src/app/layout.tsx`: Oswald + Anton + Inter Google Fonts, full SEO metadata + Open Graph, JSON-LD HairSalon schema.
- Built `src/components/barbershop/icons.tsx`: 20 inline line-SVG barber icons.
- Built `src/components/barbershop/data.ts`: single source of truth — site info, nav, hero stats, ticker, 8 services (2 popular), 4 masters (with bios/quotes/stats), 6 works, 5 reviews, 8 FAQs, messengers.
- Built `src/components/barbershop/use-reveal.ts`: IntersectionObserver scroll-reveal hook.
- Built `src/components/barbershop/shared.tsx`: `Eyebrow`, `SectionShell` (with watermark), `SectionHeading`, `RivetDivider`.
- Built `src/app/page.tsx` — comprehensive single-page site with all sections inline:
  - `ScrollProgress` — fixed brass→rust gradient bar tracking scroll %.
  - `Header` — fixed header: marquee ticker + brand mark + desktop nav (underline sweep) + phone + Book button + burger menu (full-screen mobile overlay).
  - `Hero` — full-viewport hero with Ken Burns bg, eyebrow, Anton headline "Cuts with character." (rust accent), 2 CTAs, 4-stat grid.
  - `About` — image placeholder + 12-yrs badge + 3-paragraph philosophy ("Not a trend. A trade.") + trade pillars.
  - `Services` — 8-card grid with "Most booked" badges on popular services, hover sweep, price turns rust on hover.
  - `Masters` — 4 portrait cards (placeholder images, nickname tag, specialty, experience).
  - `Portfolio` — filterable 6-image grid (All/Cuts/Beards/Shaves) with count badges, corner ticks, hover zoom.
  - `Booking` — **Sonline integration**: HTML comment in DOM, `<div id="sonline-widget">` with tel: fallback + WhatsApp/Telegram messenger band + phone CTA + hours/address.
  - `BookingForm` — full lead-capture form (name, phone, service select, master select, date, time, notes) posting to `/api/booking` with loading/success/error states.
  - `Reviews` — 5 star-rated cards + overall rating badge.
  - `Faq` — 8-item accordion (single-open, + icon rotates to ×).
  - `Contacts` — address/phone/hours rows + live Yandex Maps iframe (dark-mode filter) + socials row.
  - `Footer` — big wordmark strip, 4-column links, bottom bar, `BackToTop`, `MobileStickyBar`.
- Built 4 API routes:
  - `POST/GET /api/booking` — creates/ lists booking requests.
  - `POST/GET /api/reviews` — creates pending / lists approved reviews.
  - `GET/PATCH /api/reviews/moderate` — admin moderation (protected by `x-admin-key`).
  - `POST/GET /api/subscribe` — email signup (upsert).
- Created `public/robots.txt` (Disallow /api/, Sitemap reference).
- Created `src/app/sitemap.ts` (dynamic sitemap with 9 section anchors).

Image generation:
- Attempted to generate 11 barbershop images via z-ai CLI and SDK — both failed with `401: missing X-Token header` (the API token isn't configured in this fresh environment).
- The site gracefully handles missing images: the `About`, `Masters`, and `Portfolio` sections use dark industrial placeholder slabs with text labels (e.g. "Barbershop interior", master name, work title) — the loft-industrial aesthetic makes this look intentional.

Dev server stability:
- The Next.js dev server process gets killed between bash tool calls (sandbox limitation). Workaround: run the dev server + all QA in a single bash session.
- Verified in a single session: HTTP 200 on all endpoints, all 3 APIs create records, all 10 sections render, Sonline widget present, JSON-LD present, lint clean, browser screenshot captured with no errors.

QA / verification summary:
- Lint clean. HTTP 200 on /, /api/booking, /api/reviews, /api/subscribe, /sitemap.xml, /robots.txt. /api/reviews/moderate 401 (correct). /nonexistent 404.
- All 10 section anchors present (top, about, services, masters, work, booking, booking-form, reviews, faq, contacts).
- `#sonline-widget` container present with the maintainer HTML comment.
- JSON-LD HairSalon schema present.
- Booking API: POST returns `{ok:true,id}`. Reviews API: POST returns `{ok:true,id}`. Subscribe API: POST returns `{ok:true,id}`.
- No console errors. Screenshot captured successfully.

Stage Summary:
- Entire site rebuilt from scratch in one round: Next.js 16 + Tailwind v4 + Prisma + 4 API routes + 3 DB models.
- 10 sections, loft-industrial design system, SEO (metadata + Open Graph + JSON-LD), sitemap, robots.txt.
- All APIs functional and verified.
- Images use graceful dark placeholders (API token not available in this environment).

Unresolved / next-phase priorities:
- **Images**: z-ai API token not configured in this environment — generate barbershop images when token is available, or use external image URLs.
- **Sonline widget**: placeholder — paste real embed code.
- **Admin UI**: /admin route not rebuilt this round (API exists).
- **OG image**: opengraph-image route not rebuilt.
- **404 page**: not-found.tsx not rebuilt.
- **Premium features from prior rounds**: command palette, scroll-spy side dots, master bio modals, before/after slider, testimonials carousel, today's-slots widget, hours status, gift cards, journal, newsletter, loading state — not yet rebuilt.
- **Dev server stability**: process gets killed between bash calls — run server + QA in a single session.

---
Task ID: 12 (i18n — Russian primary + EN toggle)
Agent: main (user request)
Task: Make Russian the primary language with a language toggle button (RU/EN).

Work Log:
- Created `src/components/barbershop/translations.ts` — full bilingual dictionary (RU + EN) covering every text string: nav, hero, ticker, about, services (8 items), masters (4 items with bios/quotes/stats), portfolio (6 items + filters), booking, booking form (all labels/placeholders/states), reviews (5 items), FAQ (8 items), contacts, footer, UI buttons.
- Created `src/components/barbershop/i18n.tsx` — React Context i18n system:
  - `I18nProvider` wraps the app, manages `lang` state (RU default).
  - Saves language choice to `localStorage` (`ironoak_lang` key).
  - Updates `<html lang>` attribute on language change.
  - `useI18n()` hook returns `{ lang, t, setLang, toggle }`.
- Updated `src/app/layout.tsx`:
  - `<html lang="ru">` (Russian primary).
  - Wrapped body in `<I18nProvider>`.
  - SEO metadata in Russian (title, description, keywords, Open Graph locale `ru_RU`).
  - JSON-LD schema in Russian (address in Cyrillic).
  - Font subsets: added `"cyrillic"` to Oswald and Inter (Anton doesn't support Cyrillic — browser falls back to Oswald for Cyrillic chars automatically).
- Rewrote `src/app/page.tsx` — all 10 sections now use `useI18n()` for text:
  - Added `LangToggle` component (RU/EN button in header, active language in rust).
  - All section headings, descriptions, labels, button text, form fields, FAQ items, reviews, footer — pulled from translations.
  - Services/masters/works: icons and images from `data.ts`, text from translations (mapped by index).
  - Ticker, nav, mobile menu — fully translated.
  - Booking form: all labels, placeholders, select options, success/error states translated.
- Verified via agent-browser:
  - Default language: RU — `<html lang="ru">`, hero shows «Стрижки с характером.», ticker shows «ВОЗЬМЁМ БЕЗ ЗАПИСИ», nav shows «О нас / Услуги / Мастера / Работы / Отзывы / Вопросы / Контакты».
  - Toggle to EN: hero changes to «Cuts with character.», all text switches to English.
  - Toggle back to RU: text returns to Russian.
  - No console errors. Lint clean. All 10 sections present.
  - Language choice persists in localStorage.

Stage Summary:
- Site is now bilingual: Russian (primary) + English (toggle).
- Language toggle button (RU/EN) in the header, active language highlighted in rust.
- Selection persists across sessions via localStorage.
- All text content, SEO metadata, and JSON-LD schema are fully translated.
- Cyrillic rendering: Oswald + Inter fonts include Cyrillic subsets; Anton falls back to Oswald for Cyrillic chars (per-character browser fallback).

---
Task ID: 13 (связка с собственной CRM вместо Soline)
Agent: main (user request)
Task: Убрать сторонний сервис онлайн-записи (Sonline, у-шаха.рф/book.html?m=sah744), поставить фирменный логотип и подключить собственную CRM (shax-crm) — дешевле и стабильнее подписки.

Work Log:
- Логотип: добавлен компонент `LogoMark` (icons.tsx) — точная цветная копия фирменного знака `src/app/icon.svg` (тёмный квадрат #121212, медно-рыжая «Ш» с расчёской и ножницами, rx=14). Установлен в: шапку (был монохромный BrandMark), мобильное меню, футер. BrandMark остался как декоративный «ватермарк» в секции «О нас».
- bookingUrl (data.ts): вместо внешней ссылки на Soline — переменная `NEXT_PUBLIC_BOOKING_URL` (задаётся при сборке), по умолчанию якорь `#booking`. Все 4 кнопки записи (шапка, hero, мобильное меню, карточка записи) используют общий `bookingLinkProps`: внешний адрес открывается в новой вкладке, якорь — обычный переход.
- В карточку записи добавлена строка-фолбэк «Или позвони: +7 925 038-75-74» (переводы RU/EN `booking.phoneFallback`) — запись не зависит от работоспособности виджета.
- Удалена мёртвая секция BookingForm (не рендерилась; её POST /api/booking на статическом хостинге возвращал 404 — API-роуты вырезаются статической сборкой). Роль формы выполняет виджет CRM.
- Переводы: удалён блок `bookingForm` (тип + RU + EN), добавлен `booking.phoneFallback`.
- Workflow static-deploy.yml: шаг Build static export теперь пробрасывает `NEXT_PUBLIC_BOOKING_URL` из переменной репозитория `BOOKING_URL` (Settings → Secrets and variables → Actions → Variables). Пустая переменная = кнопки ведут на #booking + телефон.
- Проверено: lint чисто, статическая сборка (STATIC_EXPORT=1) успешна, скриншоты (шапка/запись/футер/мобильное меню) — логотип и фолбэк на месте, ошибок рендера нет.

Stage Summary:
- Сайт больше не зависит от Soline: кнопки записи ведут на собственный виджет CRM (адрес — одна переменная GitHub) либо на секцию записи с телефоном.
- Фирменный логотип стоит в шапке, мобильном меню и футере; favicon тот же знак.
- Связка: stal-barbershop (статика на Timeweb Apps, от 1 ₽/мес) + shax-crm (Docker, ~188 ₽/мес) + Telegram-бот + PWA-пуши — все уведомления бесплатны, чужих сервисов нет.
