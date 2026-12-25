# MisarPost TypeScript SDK

> Schedule, publish, generate and analyze social content from TypeScript — every MisarPost API endpoint, typed, with retries and upgrade offers built in.

[![npm](https://img.shields.io/npm/v/@misarpost/sdk)](https://www.npmjs.com/package/@misarpost/sdk)
[![license](https://img.shields.io/badge/license-MIT-green)](./LICENSE)

**20 resource groups · 132 methods · ESM + CJS · zero runtime dependencies**

MisarPost is the AI social command center: publish to X, LinkedIn, Instagram, Threads, Bluesky, TikTok and more from one API, repurpose long-form content with ContentRipple, research trends with TrendPulse and write in your own voice with PersonaForge.

The resource layer is generated from the API's own route tree, so the SDK always matches the server — every key-authenticated endpoint is a method here.

---

## Install

### npm

```bash
npm install @misarpost/sdk
```

### pnpm

```bash
pnpm add @misarpost/sdk
```

### yarn

```bash
yarn add @misarpost/sdk
```

### bun

```bash
bun add @misarpost/sdk
```

---

## Authentication

Create an API key at https://post.misar.io/dashboard/api-keys. It starts with `mpk_` and is
sent as `Authorization: Bearer mpk_…`. Each key carries scopes (`posts:read`,
`schedule:write`, `generate:write`, …); a call outside them answers **403** with
`code: "insufficient_scope"`. New keys get every scope unless you narrow them.

```ts
import { MisarPostClient } from "@misarpost/sdk";

const post = new MisarPostClient(process.env.MISARPOST_API_KEY!);
```

---

## Resources

Every group the client exposes, every method on it, and the scope a key needs.

| Resource | Methods | Scopes |
| --- | --- | --- |
| `post.analytics` | `stats`, `trends` | `analytics:read` |
| `post.composer` | `discordChannels`, `hashnodePublications`, `hashnodeTags`, `lemmyCommunities`, `listmonkLists`, `listmonkTemplates`, `mediaCheck`, `mediumPublications`, `pinterestBoards`, `pinterestSections`, `redditFlairs`, `slackChannels`, `whopForums` | `connections:read` |
| `post.connections` | `channelAccess`, `list`, `plugs`, `region`, `updatePlugs`, `wordpressTaxonomies` | `connections:read`, `connections:write` |
| `post.contentripple` | `deleteHistory`, `feed`, `history`, `parse`, `repurpose`, `schedule`, `updateVariants`, `usage` | `posts:write`, `generate:write`, `posts:read`, `schedule:write` |
| `post.drafts` | `create`, `list` | `posts:write`, `posts:read` |
| `post.generate` | `adapt`, `audio`, `create`, `enhance`, `hashtags`, `image`, `imageLocal`, `ink`, `localCheck`, `localSave`, `models`, `optimize`, `plan` | `generate:write`, `posts:read` |
| `post.growth` | `createShowcase`, `domainBoost`, `listShowcase`, `nextOpportunity`, `opportunities`, `overview`, `playbooks`, `rolloutPlan`, `showcaseVerify`, `urlAudit`, `verifyBacklinks` | `posts:write`, `generate:write`, `posts:read`, `analytics:read` |
| `post.listings` | `kit`, `list`, `listProfile`, `update`, `updateProfile` | `listings:write`, `listings:read` |
| `post.media` | `delete`, `list`, `update` | `media:write`, `media:read` |
| `post.notifications` | `list`, `readAll`, `update` | `notifications:read`, `notifications:write` |
| `post.personaforge` | `approveReplies`, `bio`, `createCompetitors`, `createPersona`, `createReplies`, `createVoice`, `deletePersona`, `generate`, `getPersona`, `getVoice`, `listCompetitors`, `listPersonas`, `listReplies`, `personaStatus`, `updatePersona` | `personas:write`, `generate:write`, `personas:read` |
| `post.posts` | `calendar`, `cancel`, `delete`, `get`, `list`, `reply`, `retry`, `revert`, `revertBatch`, `schedule`, `share`, `unshare`, `update` | `posts:read`, `posts:write`, `schedule:write` |
| `post.postTags` | `create`, `delete`, `list`, `update` | `posts:write`, `posts:read` |
| `post.postTemplates` | `create`, `delete`, `get`, `list`, `update` | `posts:write`, `posts:read` |
| `post.promptTemplates` | `create`, `delete`, `list`, `update` | `posts:write`, `posts:read` |
| `post.schedule` | `batch` | `schedule:write` |
| `post.trendpulse` | `createPlatformContent`, `digest`, `fetch`, `hooks`, `list`, `listPlatformContent`, `performance`, `pipeline`, `refresh`, `usePlatformContent` | `trends:write`, `trends:read`, `analytics:read`, `schedule:write` |
| `post.video` | `avatars`, `generate`, `script`, `status`, `voices` | `media:read`, `generate:write` |
| `post.webhooks` | `createOutbound`, `deleteOutbound`, `listOutbound`, `updateOutbound` | `webhooks:write`, `webhooks:read` |
| `post.workspaces` | `addMember`, `create`, `list`, `members`, `removeMember` | `workspaces:write`, `workspaces:read` |

Every method takes its path parameters positionally, then a JSON `body` (when the endpoint reads one), then an optional `query` object and per-call `options` (`signal`, `headers`).

---

## Client

| Thing | Detail |
| --- | --- |
| Entry point | `new MisarPostClient(apiKey, { baseURL, maxRetries: 3, timeoutMs: 30_000, fetch })` |
| `baseURL` | `https://api.misar.io/post` (also served at `https://post.misar.io/api`) |
| Transport | the platform `fetch` (Node 18+, Deno, Bun, browsers, edge runtimes) |
| Retried | `429` throttles, `500`, `502`, `503`, `504` and network failures — exponential backoff from 200 ms, honouring `Retry-After` |
| Never retried | plan refusals (`MisarPostPlanLimitError`) |
| Errors | `MisarPostError`, `MisarPostNetworkError`, `MisarPostPlanLimitError` |
| Also exported | `paginate`, `verifyWebhookSignature` |

---

## Quick start

```ts
import { MisarPostClient } from "@misarpost/sdk";

const post = new MisarPostClient(process.env.MISARPOST_API_KEY!);

const { accounts } = await post.connections.list<{ accounts: { id: string; platform: string }[] }>();

const draft = await post.generate.create({ prompt: "Announce our v2 launch", platforms: ["linkedin"] });

await post.posts.schedule({
  accountIds: [accounts[0].id],
  content: "We just shipped v2 🚀",
  scheduledAt: new Date(Date.now() + 3_600_000).toISOString(),
});
```

## Pagination

List endpoints take `?page=` and report `totalPages`:

```ts
import { paginate } from "@misarpost/sdk";

for await (const page of paginate((n) => post.posts.list<{ posts: unknown[]; totalPages: number }>({ status: "queued", page: n }))) {
  console.log(page.posts.length);
}
```

## Plan limits

When a monthly allowance is spent, or a feature is not on the plan, the API answers
**402** with `code: "plan_limit_exceeded"` and an `upgrade` offer. The SDK detects the
code before it looks at the status, throws `MisarPostPlanLimitError`, and **never retries
it** — retrying cannot help until the allowance resets or the plan changes. All copy
(headline, plans, prices, URLs) comes from the server.

```ts
import { MisarPostPlanLimitError } from "@misarpost/sdk";

try {
  await post.generate.enhance({ content: "…" });
} catch (err) {
  if (err instanceof MisarPostPlanLimitError) {
    console.log(err.offer?.headline, err.offer?.cta);
    console.log("Upgrade:", err.upgradeUrl, "resets in", err.retryAfter, "s");
  } else throw err;
}
```

Successful metered calls carry `x-misar-usage-*` headers so you can warn at 80%.

## Webhooks

Outbound webhook deliveries carry `X-MisarPost-Signature: sha256=<hex>` — HMAC-SHA256 of
the raw body with the endpoint's `mpwh_` secret:

```ts
import { verifyWebhookSignature } from "@misarpost/sdk";

const ok = await verifyWebhookSignature(secret, rawBody, req.headers.get("x-misarpost-signature"));
```

## Method reference

| Call | HTTP | Scope |
| --- | --- | --- |
| `post.analytics.stats()` | `GET /stats` | `analytics:read` |
| `post.analytics.trends()` | `GET /analytics/trends` | `analytics:read` |
| `post.composer.discordChannels()` | `GET /composer/discord/channels` | `connections:read` |
| `post.composer.hashnodePublications()` | `GET /composer/hashnode/publications` | `connections:read` |
| `post.composer.hashnodeTags()` | `GET /composer/hashnode/tags` | `connections:read` |
| `post.composer.lemmyCommunities()` | `GET /composer/lemmy/communities` | `connections:read` |
| `post.composer.listmonkLists()` | `GET /composer/listmonk/lists` | `connections:read` |
| `post.composer.listmonkTemplates()` | `GET /composer/listmonk/templates` | `connections:read` |
| `post.composer.mediaCheck()` | `POST /composer/media-check` | `connections:read` |
| `post.composer.mediumPublications()` | `GET /composer/medium/publications` | `connections:read` |
| `post.composer.pinterestBoards()` | `GET /composer/pinterest/boards` | `connections:read` |
| `post.composer.pinterestSections()` | `GET /composer/pinterest/sections` | `connections:read` |
| `post.composer.redditFlairs()` | `GET /composer/reddit/flairs` | `connections:read` |
| `post.composer.slackChannels()` | `GET /composer/slack/channels` | `connections:read` |
| `post.composer.whopForums()` | `GET /composer/whop/forums` | `connections:read` |
| `post.connections.channelAccess()` | `GET /channel-access/me` | `connections:read` |
| `post.connections.list()` | `GET /connections` | `connections:read` |
| `post.connections.plugs()` | `GET /connections/:accountId/plugs` | `connections:read` |
| `post.connections.region()` | `PATCH /connections/:accountId/region` | `connections:write` |
| `post.connections.updatePlugs()` | `PATCH /connections/:accountId/plugs` | `connections:write` |
| `post.connections.wordpressTaxonomies()` | `GET /connections/:accountId/wordpress-taxonomies` | `connections:read` |
| `post.contentripple.deleteHistory()` | `DELETE /contentripple/history` | `posts:write` |
| `post.contentripple.feed()` | `POST /contentripple/feed` | `generate:write` |
| `post.contentripple.history()` | `GET /contentripple/history` | `posts:read` |
| `post.contentripple.parse()` | `POST /contentripple/parse` | `generate:write` |
| `post.contentripple.repurpose()` | `POST /contentripple` | `generate:write` |
| `post.contentripple.schedule()` | `POST /contentripple/schedule` | `schedule:write` |
| `post.contentripple.updateVariants()` | `PATCH /contentripple/variants` | `posts:write` |
| `post.contentripple.usage()` | `GET /contentripple` | `posts:read` |
| `post.drafts.create()` | `POST /drafts` | `posts:write` |
| `post.drafts.list()` | `GET /drafts` | `posts:read` |
| `post.generate.adapt()` | `POST /generate/adapt` | `generate:write` |
| `post.generate.audio()` | `POST /generate/audio` | `generate:write` |
| `post.generate.create()` | `POST /generate` | `generate:write` |
| `post.generate.enhance()` | `POST /generate/enhance` | `generate:write` |
| `post.generate.hashtags()` | `POST /generate/hashtags` | `generate:write` |
| `post.generate.image()` | `POST /generate/image` | `generate:write` |
| `post.generate.imageLocal()` | `POST /generate/image/local` | `generate:write` |
| `post.generate.ink()` | `POST /generate/ink` | `generate:write` |
| `post.generate.localCheck()` | `POST /generate/local-check` | `generate:write` |
| `post.generate.localSave()` | `POST /generate/local-save` | `generate:write` |
| `post.generate.models()` | `GET /generate/models` | `posts:read` |
| `post.generate.optimize()` | `GET /generate/optimize` | `generate:write` |
| `post.generate.plan()` | `POST /generate/plan` | `generate:write` |
| `post.growth.createShowcase()` | `POST /growth/showcase` | `posts:write` |
| `post.growth.domainBoost()` | `POST /growth/domain-boost` | `generate:write` |
| `post.growth.listShowcase()` | `GET /growth/showcase` | `posts:read` |
| `post.growth.nextOpportunity()` | `GET /growth/next-opportunity` | `analytics:read` |
| `post.growth.opportunities()` | `GET /growth/opportunities` | `analytics:read` |
| `post.growth.overview()` | `GET /growth/overview` | `analytics:read` |
| `post.growth.playbooks()` | `GET /growth/playbooks` | `analytics:read` |
| `post.growth.rolloutPlan()` | `POST /growth/rollout-plan` | `analytics:read` |
| `post.growth.showcaseVerify()` | `POST /growth/showcase/:id/verify` | `posts:write` |
| `post.growth.urlAudit()` | `POST /growth/url-audit` | `analytics:read` |
| `post.growth.verifyBacklinks()` | `POST /growth/verify-backlinks` | `analytics:read` |
| `post.listings.kit()` | `POST /listings/:slug/kit` | `listings:write` |
| `post.listings.list()` | `GET /listings` | `listings:read` |
| `post.listings.listProfile()` | `GET /listings/profile` | `listings:read` |
| `post.listings.update()` | `PATCH /listings/:slug` | `listings:write` |
| `post.listings.updateProfile()` | `PUT /listings/profile` | `listings:write` |
| `post.media.delete()` | `DELETE /media/:id` | `media:write` |
| `post.media.list()` | `GET /media` | `media:read` |
| `post.media.update()` | `PATCH /media/:id` | `media:write` |
| `post.notifications.list()` | `GET /notifications` | `notifications:read` |
| `post.notifications.readAll()` | `POST /notifications/read-all` | `notifications:write` |
| `post.notifications.update()` | `PATCH /notifications/:id` | `notifications:write` |
| `post.personaforge.approveReplies()` | `POST /personaforge/replies/approve` | `personas:write` |
| `post.personaforge.bio()` | `POST /personaforge/bio` | `generate:write` |
| `post.personaforge.createCompetitors()` | `POST /personaforge/competitors` | `personas:write` |
| `post.personaforge.createPersona()` | `POST /personaforge/personas` | `personas:write` |
| `post.personaforge.createReplies()` | `POST /personaforge/replies` | `personas:write` |
| `post.personaforge.createVoice()` | `POST /personaforge/voice` | `personas:write` |
| `post.personaforge.deletePersona()` | `DELETE /personaforge/personas/:id` | `personas:write` |
| `post.personaforge.generate()` | `POST /personaforge/generate` | `generate:write` |
| `post.personaforge.getPersona()` | `GET /personaforge/personas/:id` | `personas:read` |
| `post.personaforge.getVoice()` | `GET /personaforge/voice` | `personas:read` |
| `post.personaforge.listCompetitors()` | `GET /personaforge/competitors` | `personas:read` |
| `post.personaforge.listPersonas()` | `GET /personaforge/personas` | `personas:read` |
| `post.personaforge.listReplies()` | `GET /personaforge/replies` | `personas:read` |
| `post.personaforge.personaStatus()` | `GET /personaforge/personas/status/:jobId` | `personas:read` |
| `post.personaforge.updatePersona()` | `PATCH /personaforge/personas/:id` | `personas:write` |
| `post.posts.calendar()` | `GET /calendar` | `posts:read` |
| `post.posts.cancel()` | `DELETE /posts` | `posts:write` |
| `post.posts.delete()` | `DELETE /posts/:id` | `posts:write` |
| `post.posts.get()` | `GET /posts/:id` | `posts:read` |
| `post.posts.list()` | `GET /posts` | `posts:read` |
| `post.posts.reply()` | `POST /posts/:id/reply` | `posts:write` |
| `post.posts.retry()` | `POST /posts/:id/retry` | `posts:write` |
| `post.posts.revert()` | `POST /posts/:id/revert` | `posts:write` |
| `post.posts.revertBatch()` | `POST /posts/revert-batch` | `posts:write` |
| `post.posts.schedule()` | `POST /schedule` | `schedule:write` |
| `post.posts.share()` | `POST /posts/:id/share` | `posts:write` |
| `post.posts.unshare()` | `DELETE /posts/:id/share` | `posts:write` |
| `post.posts.update()` | `PATCH /posts/:id` | `posts:write` |
| `post.postTags.create()` | `POST /post-tags` | `posts:write` |
| `post.postTags.delete()` | `DELETE /post-tags/:id` | `posts:write` |
| `post.postTags.list()` | `GET /post-tags` | `posts:read` |
| `post.postTags.update()` | `PATCH /post-tags/:id` | `posts:write` |
| `post.postTemplates.create()` | `POST /post-templates` | `posts:write` |
| `post.postTemplates.delete()` | `DELETE /post-templates/:id` | `posts:write` |
| `post.postTemplates.get()` | `GET /post-templates/:id` | `posts:read` |
| `post.postTemplates.list()` | `GET /post-templates` | `posts:read` |
| `post.postTemplates.update()` | `PATCH /post-templates/:id` | `posts:write` |
| `post.promptTemplates.create()` | `POST /prompt-templates` | `posts:write` |
| `post.promptTemplates.delete()` | `DELETE /prompt-templates/:id` | `posts:write` |
| `post.promptTemplates.list()` | `GET /prompt-templates` | `posts:read` |
| `post.promptTemplates.update()` | `PATCH /prompt-templates/:id` | `posts:write` |
| `post.schedule.batch()` | `POST /schedule/batch` | `schedule:write` |
| `post.trendpulse.createPlatformContent()` | `POST /trendpulse/platform-content` | `trends:write` |
| `post.trendpulse.digest()` | `POST /trendpulse/digest` | `trends:write` |
| `post.trendpulse.fetch()` | `POST /trendpulse/fetch` | `trends:write` |
| `post.trendpulse.hooks()` | `GET /trendpulse/hooks` | `trends:read` |
| `post.trendpulse.list()` | `GET /trendpulse` | `trends:read` |
| `post.trendpulse.listPlatformContent()` | `GET /trendpulse/platform-content` | `trends:read` |
| `post.trendpulse.performance()` | `GET /trendpulse/performance` | `analytics:read` |
| `post.trendpulse.pipeline()` | `POST /trendpulse/pipeline` | `schedule:write` |
| `post.trendpulse.refresh()` | `POST /trendpulse` | `trends:write` |
| `post.trendpulse.usePlatformContent()` | `POST /trendpulse/platform-content/use` | `trends:write` |
| `post.video.avatars()` | `GET /video/avatars` | `media:read` |
| `post.video.generate()` | `POST /video/generate` | `generate:write` |
| `post.video.script()` | `POST /video/script` | `generate:write` |
| `post.video.status()` | `GET /video/status/:jobId` | `media:read` |
| `post.video.voices()` | `GET /video/voices` | `media:read` |
| `post.webhooks.createOutbound()` | `POST /webhooks/outbound` | `webhooks:write` |
| `post.webhooks.deleteOutbound()` | `DELETE /webhooks/outbound/:id` | `webhooks:write` |
| `post.webhooks.listOutbound()` | `GET /webhooks/outbound` | `webhooks:read` |
| `post.webhooks.updateOutbound()` | `PATCH /webhooks/outbound/:id` | `webhooks:write` |
| `post.workspaces.addMember()` | `POST /workspaces/:id/members` | `workspaces:write` |
| `post.workspaces.create()` | `POST /workspaces` | `workspaces:write` |
| `post.workspaces.list()` | `GET /workspaces` | `workspaces:read` |
| `post.workspaces.members()` | `GET /workspaces/:id/members` | `workspaces:read` |
| `post.workspaces.removeMember()` | `DELETE /workspaces/:id/members` | `workspaces:write` |

---

## Links

- Website — https://www.misarpost.com
- App — https://post.misar.io
- Parent — https://misar.io
- Documentation — https://docs.misar.io/post
- API reference — https://api.misar.io/post/openapi.json
- Source — https://github.com/Misar-AI/misarpost-sdks
- npm — https://www.npmjs.com/package/@misarpost/sdk

MIT © [Misar.AI](https://misar.io)
