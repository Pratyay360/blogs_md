---
title: How I have automated most of my social media accounts for free
description: >-
  Learn how to automate social media posts from your blog’s RSS feed, save time
  on sharing, and build a simple workflow using free tools.
date: '2026-09-19T11:07:00Z'
draft: false
tags:
  - bsky
  - make
  - ifttt
  - zapier
  - buffer.com
  - make.com
  - pratyay
  - social
  - media
  - automation
  - linkedin
  - twitter
isCJKLanguage: false
headless: false
slug: social-media-automation
image: >-
  https://raw.githack.com/Pratyay360/blogs_md/main/static/images/image-8e5c45.webp
---
![automating social media](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/image-8e5c45.webp)

#### Recently, I have started writing blogs as a hobby to discipline myself by building a habit which is consistent

However, writing is only half the battle. As the saying goes, "If people don't know your product exists, they can't judge its value."

To seriously grow, and sharing whatever I do with a wider audience is essential.

#### But Who Is My Target Audience?

People who are curious about technology and are accustomed to read articles.  
These specific requirements make my target audience quite niche,  
Which limits my choices of social media platforms even more limited.  
To keep people informed about my work, I can use microblogging platforms like (X twitter/threads/blue sky/ mastodon) and LinkedIn.

But writing 10 different post on 10 different platforms is a lot of work, and I am not into that.

> Also, as programmers, we tend to be "lazy" as we hate repetitive tasks,  
> Also on the other side we love doing overengineering to solve simple problems.

### *Here is what I have so far:*

1. A blog website built with a Static Site Generator (SSG).
2. An automatically generated RSS feed (handled automatically by the SSG).
3. A [Cronjob](https://en.wikipedia.org/wiki/Cron) To check for new posts.

I initially planned to use scheduled action runners like GitHub Actions to monitor an RSS feed and trigger events accordingly. However, after exploring the various developer options, I realized that many robust solutions already exist. Rather than reinvent the wheel, it makes more sense to leverage these existing tools.

### *Exploring existing automation solutions*

1. ~~iftttt.com (This is free on paper only, and unusable)~~
2. zapier.com (Very limited free plan, but at least allows performing basic automation for free)
3. **windmill.com (cloud: Very limited free plan, Can be self-hosted) has a steep learning curve.**
4. **make.com (free plan isn't that limited and this is the simplest solution in terms of UI/UX).**
5. **Zohoflow (free tier has good limits too but should be used along with [https://www.inoreader.com/](https://www.inoreader.com/))**
6. **Activepieces** (good but don't use their Ai copilot) uses **Activepieces** MCP server with some agent.

**I will be using [make.com](http://make.com) But how do I use make.com to automate my social media posting?**

1. The X (Twitter) API used to be free, but that’s now paid, so using the official API dropped. ❌
2. For threads. Though it’s free, automation platforms are yet to integrate it.
3. Mastodon is free to use on most of the platforms.
4. Same for Bluesky but it isn't free on Zapier.
5. Buffer is free on most of the automation platforms.

I have only found [make.com](https://eu1.make.com/public/shared-scenario/GT23pzkTgzg/integration-rss-linked-in-bluesky) to be the most suitable automation platform for free tier users and power users, as It barely restricts any core feature.

The only drawback is the limited monthly allowance of 1,000 credits. Similar to a Deterministic Finite Automation, each step consumes one credit, regardless of whether the operation succeeds or fails.

#### But why am I telling you all of this and why is this free? Also, will you be posting on such unsupported social media platforms manually?

**Answer is no. You don't, as we are going to use [a buffer](https://buffer.com/join/2705ce7aba72db2c064eae8f641e3bc969d060d68927db95716ea19233461d51).**

[Buffer](https://buffer.com/join/2705ce7aba72db2c064eae8f641e3bc969d060d68927db95716ea19233461d51) Is a social media aggregator and management platform which can manage up to 3 accounts for free

The X (Twitter) API is no longer free, so I use [Buffer](https://buffer.com/join/2705ce7aba72db2c064eae8f641e3bc969d060d68927db95716ea19233461d51) for that part of the workflow.

[Make.com](https://eu1.make.com/public/shared-scenario/GT23pzkTgzg/integration-rss-linked-in-bluesky) Lets you connect up to 3 actions in a chain on the free plan. At the time of writing, using my referral link may include a promotional credit 

Buffer is generous enough to allow you to connect 3 social media accounts and manage them for free.  
But you can at most post 10 posts per day on the free plan, which is more than enough for me.

So you can hook 3 accounts to buffer and two on [Make.com.](https://eu1.make.com/public/shared-scenario/GT23pzkTgzg/integration-rss-linked-in-bluesky)

> The workflow consumes 4 credits per new post. If you post too frequently, you will be limited to approximately 8 per day (4 credits × 30 days × 8 runs = 960 credits).
>
> To avoid exhausting the free limits, it is recommended to poll executions at 3 hour intervals. Additionally, since the workflow spends most of its time polling, it only consumes one task per run.

![buffer accounts](https://github.com/user-attachments/assets/a1f0305f-489e-4db4-bd8f-0c2a4e17048e)

![buffer accounts page](https://github.com/user-attachments/assets/76488289-af8a-42d3-b16a-5559d02037df)

![make](https://github.com/user-attachments/assets/c6150ea7-bdf5-4333-8600-1d710dc30ea8)

![make workflow](https://github.com/user-attachments/assets/2e2778ed-f48f-48d9-ae06-17f80d41b723)

[Visit make with my referral link. (for 1st month free pro)](https://www.make.com/en/register?pc=realpratyay)

All this automation for absolutely free and with no credit card.
