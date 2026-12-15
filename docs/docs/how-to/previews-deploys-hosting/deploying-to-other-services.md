---
title: Deploying to Other Services
---

The following services support Gatsby to varying degrees. Not all advances features (like Deferred Static Generation or Server-Side Rendering) might work. To get the most out of Gatsby we recommend using [Gatsby Cloud](/dashboard/signup).

- [21YunBox](https://www.21cloudbox.com/solutions/deploy-gatsby-in-china.html)
- [Clodui](https://www.clodui.com/docs/guides/how-to-deploy/deploying-gatsby-website/)
- [Cloudflare Workers](https://developers.cloudflare.com/workers/framework-guides/web-apps/more-web-frameworks/gatsby/)
- [Cloudflare Pages](https://developers.cloudflare.com/pages/framework-guides/deploy-a-gatsby-site/)
- [DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-deploy-a-gatsby-application-to-digitalocean-app-platform)
- [Kinsta](https://kinsta.com/docs/gatsby-static-site-example/)
- [KintoHub](https://www.kintohub.com/examples/gatsby/gatsby-example/)
- [Render](https://render.com/docs/deploy-gatsby)
- [Surge](https://surge.sh/help/getting-started-with-surge)
- [tiiny.host](https://tiiny.host/)
- [Flightcontrol](https://www.flightcontrol.dev/docs/reference/examples/gatsby?ref=docs-gatsby)

## Cloudflare Workers

You can deploy a static Gatsby site to Cloudflare Workers with [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/) using the [`cf` CLI](https://developers.cloudflare.com/cf/) or Git-triggered [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/).

### Deploy with the `cf` CLI

1. Install the `cf` CLI with a current Node.js LTS release (or run commands with `npx cf@latest`):

   ```shell
   npm install --global cf@latest
   ```

2. Build your Gatsby site so the `public` directory exists:

   ```shell
   gatsby build
   ```

   To preview the built site locally, run `gatsby serve`.

3. Sign in to Cloudflare (first time only) and deploy:

   ```shell
   cf auth login
   cf deploy ./public
   ```

   Run `gatsby build` before each deployment to include your latest changes.

To serve Gatsby's generated `public/404.html` page for unmatched routes, install `cf` locally (`npm install --save-dev cf@latest`) and create [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) in the project root. Use your Worker name and set `notFoundHandling: "404-page"` under `worker.assets`:

```ts:title=cloudflare.config.ts
import { defineConfig } from "cf/config"

export default defineConfig({
  worker: {
    name: "my-gatsby-site",
    compatibilityDate: "2026-12-08",
    assets: {
      notFoundHandling: "404-page",
    },
  },
})
```

Setting `"type": "module"` in `package.json` (with `gatsby-config.mjs` or `gatsby-config.ts`) avoids Node.js module-type warnings when loading `cloudflare.config.ts`.

### Deploy from Git with Workers Builds

For continuous deployments from GitHub or GitLab, connect your repository in the Cloudflare dashboard using [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/):

- **Build command**: `npm run build` (or `gatsby build`)
- **Deploy command**: `npx --yes cf@latest deploy ./public` (or `npx cf deploy ./public` with `cf` installed as a dev dependency)

For more details, see the [Gatsby on Cloudflare Workers guide](https://developers.cloudflare.com/workers/framework-guides/web-apps/more-web-frameworks/gatsby/).
