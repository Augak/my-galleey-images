# Next.js & Cloudinary example app

This example shows how to create an image gallery site using Next.js, [Cloudinary](https://cloudinary.com), and [Tailwind](https://tailwindcss.com).

## Deploy your own

Deploy the example using [Vercel](https://vercel.com?utm_source=github&utm_medium=readme&utm_campaign=next-example) or view the demo [here](https://nextconf-images.vercel.app/)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/vercel/next.js/tree/canary/examples/with-cloudinary&project-name=nextjs-image-gallery&repository-name=with-cloudinary&env=NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME,CLOUDINARY_API_KEY,CLOUDINARY_API_SECRET,CLOUDINARY_FOLDER&envDescription=API%20Keys%20from%20Cloudinary%20needed%20to%20run%20this%20application.)

Check out our [Next.js deployment documentation](https://nextjs.org/docs/deployment) for more details.

## How to use

Execute [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app) with [npm](https://docs.npmjs.com/cli/init), [Yarn](https://yarnpkg.com/lang/en/docs/cli/create/), or [pnpm](https://pnpm.io) to bootstrap the example:

```bash
npx create-next-app --example with-cloudinary with-cloudinary-app
```

```bash
yarn create next-app --example with-cloudinary with-cloudinary-app
```

```bash
pnpm create next-app --example with-cloudinary with-cloudinary-app
```

## References

- Cloudinary API: https://cloudinary.com/documentation/transformation_reference

---

## Project guide

![My Galleey Images — cloud photo index mark](docs/my-galleey-images-mark.svg)

This repository is a Next.js Pages Router gallery example: the home page queries a configured Cloudinary folder at build time, generates blur placeholders, and displays the result with photo-detail navigation. The existing demo link above is the preview; no replacement screenshot is claimed.

### Source-backed stack

- Next.js Pages Router, React 18, and TypeScript (`pages/*.tsx`, `package.json`). The manifest specifies `next: latest`, so it does not pin a Next.js release.
- Tailwind CSS 3, PostCSS, and Autoprefixer (manifest and config).
- Cloudinary Node SDK (`cloudinary` dependency and `utils/cloudinary`); `getStaticProps` searches `CLOUDINARY_FOLDER`, sorts by `public_id`, and requests up to 400 images.
- `next/image` permits the `res.cloudinary.com` image host in `next.config.js`.

### Configure a checkout

The README's original bootstrap options above are preserved. For an existing checkout, the manifest defines these scripts and dependencies:

```sh
npm install
cp .env.local.example .env.local
# Set all four Cloudinary values in .env.local before running
npm run dev
```

Set `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`, and `CLOUDINARY_FOLDER`. Keep the API secret server-side and out of version control. `npm run build`, `npm start`, and `npm run lint` are also declared in `package.json`.

Use credentials and a folder configured in your own Cloudinary account; this guide does not claim a deployment was tested. `public/og-image.png` is an Open Graph asset, not a verified screenshot, so no screenshot was added.