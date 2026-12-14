# Devlents

A community platform for sharing small UI components. Developers write a component in HTML and CSS (or Tailwind CSS) with a live preview, submit it for review, and everyone can browse, upvote and favourite what gets published.

## Features

- Component editor with Monaco and a live preview, for plain CSS or Tailwind CSS components
- Moderation flow: drafts, review, published and rejected, with notifications to the author
- Browse by category and tag, search, filter and paginate
- Upvotes, favourites and view counts per component
- Accounts with Google, GitHub or email and password, email verification and password reset over SMTP
- Public profiles with avatar upload (Cloudinary)
- In-app feedback form and an admin area for components, users and feedback, with roles (user, manager, admin, super admin)
- Activity log of signups, role changes and component changes

## Tech stack

Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, NextAuth.js, Prisma, PostgreSQL, Monaco Editor, Cloudinary, Nodemailer.

## Quick start

```bash
git clone https://github.com/fabwaseem/devlents.git
cd devlents
npm install
cp .env.example .env     # fill in the values
npm run db:push
npm run dev              # http://localhost:3000
```

Other scripts: `npm run build`, `npm run start`, `npm run lint`, `npm run db:studio`.

## Environment variables

| Name | Purpose |
| --- | --- |
| `POSTGRES_PRISMA_URL`, `POSTGRES_URL_NON_POOLING` | PostgreSQL connection strings used by Prisma |
| `NEXTAUTH_URL`, `NEXTAUTH_SECRET` | NextAuth configuration |
| `BASE_URL` | Public URL of the app |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google OAuth |
| `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` | GitHub OAuth |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Image uploads |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | Outgoing email |

The app validates these at start-up (`src/env.js`), so all of them must be set.

## Deploy

Deploy as a standard Next.js app with a PostgreSQL database. Set the variables above, then run `npm run db:push` against the production database.

## License

[MIT](LICENSE)

Built by [Waseem Anjum](https://fabwaseem.com).
