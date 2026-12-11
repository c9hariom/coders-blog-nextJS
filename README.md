# coders-blog-nextJS

A simple developer blog built with Next.js 14 (pages router) and Tailwind CSS. Posts are JSON files in `blogposts/`, served through API routes with infinite scroll on the blog page; the contact form saves submissions as JSON files in `contactData/` (gitignored).

## Run
```bash
yarn install
yarn dev   # http://localhost:3000
```

## Structure
- `pages/` – home, about, blog, `blogpost/[slug]`, contact, and `api/` routes
- `blogposts/` – post content (one JSON per post)
- `component/` – nav, footer, loader
