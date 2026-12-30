---
title: Deploying a nextjs app on cloudflare pages
description: >-
  A practical walkthrough of deploying a Next.js app to Cloudflare Pages,
  previously posted on hashnode.
date: '2024-02-14T14:55:00Z'
draft: false
slug: nextjs-cloudflare-pages
tags:
  - nextjs
  - cloudflare
  - opensource
  - pages
image: >-
  https://cdn.hashnode.com/res/hashnode/image/upload/v1707916073390/77824d3d-b306-42f4-962c-6ef9474431ce.png
---
Cloudflare Pages is a strong alternative to serverless platforms like Vercel or Netlify. Cloudflare Pages offers a generous free tier with unlimited bandwidth and requests, while other platforms set lower limits (for example, Vercel's free tier has bandwidth limits and commercial-use restrictions).

You can compare the pricing of [Vercel](https://vercel.com/pricing),
[Netlify](https://www.netlify.com/pricing), and [Cloudflare Pages](https://www.cloudflare.com/en-in/plans/developer-platform/).

Cloudflare Pages does not support server-side rendering (SSR) in the same way Vercel does. Pages are statically rendered or served from the edge, which is the main trade-off. For many side projects and content-heavy apps, unlimited bandwidth and requests on the free tier can be more practical than paying for SSR and platform-specific optimizations.

Now let's see how to use Cloudflare pages along with NEXT.JS,

## Create a [next](https://nextjs.org/docs) project with

`npx create-next-app@latest`

![Terminal Next](https://cdn.hashnode.com/res/hashnode/image/upload/v1707913117934/664bb591-d118-4194-a2a3-ceace1a04c56.png)

upload project to [GitHub](https://github.com/Pratyay360/test-app)

![github page](https://cdn.hashnode.com/res/hashnode/image/upload/v1707913665642/98789bc9-d8ff-4a84-8a5a-5e3d8f92fc2b.png)

Open [Cloudflare homepage](https://www.cloudflare.com/) Login and in dashboard go to workers and pages

![cloudflare dashoard](https://cdn.hashnode.com/res/hashnode/image/upload/v1707913912594/7f2ec47c-58cb-4eab-8f87-22388289dcfb.png)

click on create application

![workers and pages](https://cdn.hashnode.com/res/hashnode/image/upload/v1707914039120/52ed78aa-17a3-4d47-9a78-2abfd5e0d252.png)

Click on pages and on connect to git

![create application](https://cdn.hashnode.com/res/hashnode/image/upload/v1707914223044/0cd32b05-f5fc-496f-82ba-431edd6e8194.png)

Link your git repository and begin setup and choose Next.Js in the framework section

![deploy options](https://cdn.hashnode.com/res/hashnode/image/upload/v1707914357980/be577f2e-5a2f-4c29-b6c2-7b498e1cb9e5.png)

leave everything as it is if you are not using environment variables. If you are using environment variables then click on the option and add your environment variables.

Hit the `Save and Deploy` button.

There will be a error while opening the generated site like

![Flag error](https://cdn.hashnode.com/res/hashnode/image/upload/v1707914929214/73c90bb4-8ed5-4d77-8646-7c48a387cc35.png)

you have to copy the flag `nodejs_compat` and go to settings of the deployment and open functions window in it.

![settings](https://cdn.hashnode.com/res/hashnode/image/upload/v1707915246626/ba8527d6-4eef-48fa-a3c0-32b3f6877fa6.png)

In functions window there is an option to add compatibility flags add the copied text in both Production and Preview Options.

![flags](https://cdn.hashnode.com/res/hashnode/image/upload/v1707915352071/1ef9d53d-a0c4-4cc8-97f5-a0addf38bd30.png)

Also change the Compatibility date to the nearest one (if not configured automatically)

![compatibility date](https://cdn.hashnode.com/res/hashnode/image/upload/v1707915435201/e5f8a643-8c37-46ac-ac5a-4a25c5b38423.png)

After Doing everything thoroughly you have to redeploy the app by clicking on retry deployment.

![retry deployment](https://cdn.hashnode.com/res/hashnode/image/upload/v1707915677923/cc8eca20-0e03-42e3-849e-c04d975cf3d7.png)

After doing all the steps correctly the Next.Js app will be deployed in [Cloudflare Pages](https://test-app-kjx.pages.dev/)

### Result

![result](https://cdn.hashnode.com/res/hashnode/image/upload/v1707916073390/77824d3d-b306-42f4-962c-6ef9474431ce.png)

If you run into issues during deployment, check the Functions compatibility flags and retry the deployment after saving changes.
