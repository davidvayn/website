This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

Use Node.js 22.13 or newer and install the locked dependencies with `npm ci`.
The project `.npmrc` uses HTTPS for package downloads and security audits.

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

## Dependency maintenance

Run `npm outdated` and `npm audit` to check versions and known advisories.
After updates, run `npm run lint`, `npm run build`, and `npx playwright test`.
Install the test browsers first with `npx playwright install` if needed.

ESLint stays on 9.x because the React accessibility lint plugin does not yet
support ESLint 10. TypeScript stays on 6.0.x because typescript-eslint currently
supports versions below 6.1. Node type definitions track the minimum runtime's
22.x API. Revisit these constraints when their upstream tooling adds support.
The Gemini SDK uses an explicit `v1beta` API version to preserve the existing
integration across the SDK 3 upgrade.
