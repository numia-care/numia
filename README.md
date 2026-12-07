This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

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

## VAPID keys (Web Push)

The VAPID pair is generated once per project:

```bash
pnpm dlx web-push generate-vapid-keys
```

Put the result in `.env.local`:

- `NEXT_PUBLIC_VAPID_PUBLIC_KEY` — public, passed to the browser for `pushManager.subscribe`.
- `VAPID_PRIVATE_KEY` — private, used only by the server when sending pushes (cron / edge function).

**In Vercel**, the same values are added under Project Settings → Environment Variables (for Production and Preview). Without them Web Push doesn't work.

**Key rotation.** If the private key leaks, we regenerate the pair. Then all existing `push_subscriptions` stop working and users will have to resubscribe.

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

## Development

Numia is written with the help of an AI coding assistant. Architectural
decisions, the cryptography, and anything touching medical safety are made and
reviewed by a human before it ships.

## Security

Found a vulnerability? Please report it privately rather than opening a public
issue — see [SECURITY.md](SECURITY.md).

## License

Licensed under the GNU Affero General Public License v3.0 only — see
[LICENSE](LICENSE) for the full text.

AGPL means that if you run a modified version of Numia as a network service,
the people using it are entitled to its source. That is deliberate: this app
holds medical and transition data, and the ability to check what the code
actually does is part of what makes it trustworthy.
