# monerbhab.com

Anonymous one-to-one text chat. Static front end (`index.html`) plus four Vercel
serverless functions (`api/`) that match people through Upstash Redis.

## Deploy
1. Push this folder to a GitHub repo, then import it at vercel.com/new
   (or run `npx vercel` in this folder).
2. In the Vercel project: Storage → Create → Upstash Redis (Marketplace). Connect it
   to the project. This adds the `KV_REST_API_URL` / `KV_REST_API_TOKEN` variables
   automatically (the code also accepts `UPSTASH_REDIS_REST_URL` / `_TOKEN`).
3. Redeploy, then add monerbhab.com under Settings → Domains.

## Before going public
- Add moderation and a report flow; anonymous chat gets abused.
- Add rate limiting (e.g. @upstash/ratelimit) and a Terms/Privacy page.
- Optional Bangladesh-only: check the `x-vercel-ip-country` header in a middleware.
- Polling (1.5 s) is fine for small traffic. For scale, move to WebSockets (Ably, Pusher, Supabase Realtime).
