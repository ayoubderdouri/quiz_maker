This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app).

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

You can start editing the page by modifying `app/page.js`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Documentation projet

- [doc/INDEX.md](doc/INDEX.md)
- [doc/ARCHITECTURE.md](doc/ARCHITECTURE.md)
- [doc/VALIDATION.md](doc/VALIDATION.md)
- [doc/MIGRATION.md](doc/MIGRATION.md)

## Déploiement avec Docker

Prérequis : Docker Engine avec le plugin Docker Compose.

1. Copiez `.env.example` vers `.env`, puis définissez une valeur secrète et aléatoire pour `JWT_SECRET`. Ajoutez `OPENAI_API_KEY` si vous utilisez la génération de quiz par IA et remplacez `NEXT_PUBLIC_BASE_URL` par l’URL publique de l’application.
2. Construisez et démarrez l’application :

   ```bash
   docker compose up --build -d
   ```

L’application est disponible sur le port `3000`. Les migrations Prisma sont appliquées automatiquement au démarrage. La base SQLite est conservée dans le volume Docker `quiz_data` lors des redémarrages et mises à jour.

Pour consulter les logs : `docker compose logs -f app`. Pour arrêter l’application sans supprimer les données : `docker compose down`.

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
