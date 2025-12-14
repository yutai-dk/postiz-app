## Cursor prompt: Instagram scheduled posts (Lucee + MySQL)

Use this prompt to implement a **scheduled post feature for Instagram** in a different codebase using **Lucee (CFML)** and **MySQL**, following the architecture patterns observed in this repository.

### Goal
Implement:
- Instagram authentication (OAuth) for a user.
- Selecting a specific Instagram business account to post as.
- Scheduling a post with a user-selected image and a publish time.
- A reliable background execution system that publishes at the scheduled time.

### Architecture to mirror from this repo
Model the feature as:
- A **Post row** with `publishDate` and `state=QUEUE`.
- An **Integration/Channel row** that stores OAuth tokens, account identifiers, and a flag for multi-step connection (`inBetweenSteps`).
- A background **“post”** job runner.
- Two cron “repair” tasks:
  - One that re-enqueues posts that should have run recently (safety net).
  - One that ensures future scheduled posts (next few hours) are present in the queue.

This repo uses Prisma + BullMQ + Redis. In Lucee + MySQL, replace this with:
- MySQL tables for posts/integrations/media.
- A MySQL-backed job table and Lucee scheduled tasks.

---

## 1) Database schema (MySQL)

Create or extend tables with these responsibilities.

### `integrations` (connected channels)
Stores a connected Instagram channel.

Fields:
- `id` (PK, UUID)
- `org_id` (nullable) and/or `user_id` (FK) (use your app’s ownership model)
- `provider_identifier` (VARCHAR) — set to `'instagram'`
- `internal_id` (VARCHAR) — the Instagram Business Account ID that Graph API uses
- `name` (VARCHAR)
- `picture_url` (VARCHAR)
- `profile` (VARCHAR) — username if available
- `token` (TEXT) — access token used to post
- `refresh_token` (TEXT, nullable) — if you use refresh tokens
- `token_expiration` (DATETIME, nullable)
- `in_between_steps` (TINYINT(1)) — true right after OAuth if user must still pick an IG account
- `refresh_needed` (TINYINT(1)) — set if token revoked/invalid
- `disabled` (TINYINT(1))
- `created_at`, `updated_at`, `deleted_at`

Indexes:
- (`provider_identifier`, `org_id`)
- (`provider_identifier`, `user_id`)

### `media`
Stores uploaded images.

Fields:
- `id` (PK, UUID)
- `org_id` and/or `user_id`
- `path` (VARCHAR) — storage path
- `public_url` (VARCHAR) — publicly accessible URL required by IG publish endpoints
- `type` (VARCHAR) — `'image'`
- `created_at`, `updated_at`, `deleted_at`

### `posts`
Stores scheduled posts.

Fields:
- `id` (PK, UUID)
- `org_id` and/or `user_id`
- `integration_id` (FK -> integrations.id)
- `content` (TEXT) — caption
- `image_json` (JSON/TEXT) — JSON array of media objects; MVP: exactly one image
- `publish_date_utc` (DATETIME)
- `state` (ENUM) — `QUEUE`, `PUBLISHED`, `ERROR`, `DRAFT`
- `release_id` (VARCHAR, nullable) — IG media id
- `release_url` (VARCHAR, nullable) — IG permalink
- `error` (LONGTEXT, nullable)
- `created_at`, `updated_at`, `deleted_at`

Indexes:
- (`state`, `publish_date_utc`)
- (`integration_id`, `publish_date_utc`)

### `job_queue` (MySQL-backed queue)
A durable job system replacing BullMQ.

Fields:
- `id` (VARCHAR/UUID) — use the **post id** as the job id (matches repo pattern)
- `queue_name` (VARCHAR) — `'post'`
- `run_at_utc` (DATETIME)
- `status` (ENUM) — `waiting`, `running`, `done`, `failed`
- `locked_at` (DATETIME, nullable)
- `locked_by` (VARCHAR, nullable)
- `attempts` (INT, default 0)
- `payload_json` (JSON/TEXT) — must contain `{ "id": "<postId>" }`
- `last_error` (LONGTEXT, nullable)
- `created_at`, `updated_at`

Constraints:
- Unique (`queue_name`, `id`)
- Index (`queue_name`, `status`, `run_at_utc`)

Optional:
- `post_errors` table for auditing failures (like this repo’s `Errors` model).

---

## 2) Instagram OAuth connection flow (two-step, like this repo)

Implement a multi-step connection:
- Step 1: OAuth login + token exchange.
- Step 2: user selects which IG business account/page to post as.

### Environment/config
Store:
- Facebook/Meta app credentials: `FACEBOOK_APP_ID`, `FACEBOOK_APP_SECRET`
- Frontend callback URL(s)
- A server-side state store (DB table or short-lived cache)

### Endpoints

#### GET `/api/integrations/instagram/auth-url`
Returns an OAuth URL and stores `state` server-side for ~5 minutes.

- Generate `state` random string.
- Persist: `state -> created_at, expires_at` (optionally also `user_id`).
- Return the auth URL built like:
  - `https://www.facebook.com/v20.0/dialog/oauth?client_id=...&redirect_uri=...&state=...&scope=...`

Scopes to request (minimum from this repo’s IG business flow):
- `instagram_basic`
- `pages_show_list`
- `pages_read_engagement`
- `business_management`
- `instagram_content_publish`

#### POST `/api/integrations/instagram/connect`
Body: `{ code, state, timezoneOffsetMinutes }`

- Validate and consume `state`.
- Exchange `code` for short-lived token then exchange for long-lived token.
- Validate permissions include required scopes.
- Fetch available connected accounts using Graph API:
  - `/me/accounts?fields=id,instagram_business_account,username,name,picture.type(large)&limit=500&access_token=...`
- For each page with `instagram_business_account`, fetch IG account info:
  - `/{ig_business_id}?fields=name,profile_picture_url&access_token=...`
- Create/update an `integrations` row with:
  - `provider_identifier='instagram'`
  - `token` (long-lived token)
  - `token_expiration`
  - `in_between_steps=1`
  - store whatever you need to finish step 2
- Return the list of selectable accounts:
  - `{ pageId, igBusinessId, name, pictureUrl }[]`

#### POST `/api/integrations/instagram/select-account`
Body: `{ integrationId, pageId, igBusinessId }`

- Load the integration/token.
- Fetch a **page access token**:
  - `/{pageId}?fields=access_token,name,picture.type(large)&access_token=<user_token>`
- Fetch IG username/profile:
  - `/{igBusinessId}?fields=username,name,profile_picture_url&access_token=<user_token>`
- Update `integrations`:
  - `internal_id = igBusinessId`
  - `token = <page_access_token>` (this repo uses page token for publishing)
  - `name`, `picture_url`, `profile`
  - `in_between_steps = 0`

Acceptance criteria:
- After selection, `integrations.internal_id` and `integrations.token` are ready for publishing.

---

## 3) Media upload/selection

Requirements:
- Instagram Graph publishing needs a **publicly reachable image URL**.

Implement:
- Upload endpoint or existing uploader integration.
- Persist a `media` row with `public_url`.

MVP:
- Only support 1 image (feed post).

---

## 4) Create scheduled post API (mirrors this repo’s “create post” + enqueue)

### POST `/api/posts`
Body: `{ integrationId, caption, publishAtLocal, timezoneOffsetMinutes, mediaId }`

Server behavior:
- Resolve `publish_date_utc` from local time + offset.
- Validate:
  - caption length <= 2200
  - exactly one image for MVP
  - integration exists, `in_between_steps=0`, `disabled=0`
- Insert into `posts`:
  - `state='QUEUE'`
  - `publish_date_utc`
  - `content`
  - `image_json` containing the media public URL
- Upsert into `job_queue`:
  - `queue_name='post'`
  - `id = posts.id`
  - `run_at_utc = posts.publish_date_utc`
  - `status='waiting'`
  - `payload_json={"id":"<postId>"}`

### PUT `/api/posts/:id/reschedule`
Body: `{ publishAtLocal, timezoneOffsetMinutes }`

- Update `posts.publish_date_utc`.
- Update `job_queue.run_at_utc` for the same `id`.

### DELETE `/api/posts/:id`
- Soft-delete post (`deleted_at`).
- Delete/cancel job row.

---

## 5) Background processing (Lucee scheduled tasks)

Replace the repo’s BullMQ worker + cron repair tasks with Lucee scheduled tasks.

### Task A: `process_post_queue` (every 1 minute)
Algorithm:
- Claim jobs:
  - `queue_name='post' AND status='waiting' AND run_at_utc <= UTC_TIMESTAMP()`
  - Lock/claim safely (use `SELECT ... FOR UPDATE` in a transaction, or atomic `UPDATE ... WHERE status='waiting' ... LIMIT N`).
- Mark claimed jobs `running` with `locked_by`, `locked_at`.
- For each job:
  - Load `posts` (ensure `state='QUEUE'` and not deleted)
  - Load `integrations`
  - If `integrations.refresh_needed=1` or `disabled=1` or `in_between_steps=1`: mark post `ERROR` and job `failed` (or mark refresh-needed and stop).
  - Call `InstagramProvider.publish(integration, post)`.
  - On success:
    - Update `posts.state='PUBLISHED'`, `release_id`, `release_url`
    - Mark job `done`
  - On failure:
    - Update `posts.state='ERROR'`, `posts.error`
    - Mark job `failed`, set `last_error`

### Task B: `post_now_pending_repair` (every 15–20 minutes)
Mirrors this repo’s “check pending 15 minutes back” safety net.

- Find posts:
  - `state='QUEUE'`
  - `publish_date_utc BETWEEN (UTC_TIMESTAMP() - INTERVAL 30 MINUTE) AND (UTC_TIMESTAMP() - INTERVAL 15 MINUTE)`
  - `deleted_at IS NULL`
  - And no job in `job_queue` with same id in `waiting/running`
- Enqueue immediately (insert/upsert job with `run_at_utc=UTC_TIMESTAMP()`).

### Task C: `missing_queue_repair` (hourly)
Mirrors this repo’s “missing queues for next 3 hours”.

- Find posts:
  - `state='QUEUE'`
  - `publish_date_utc BETWEEN UTC_TIMESTAMP() AND (UTC_TIMESTAMP() + INTERVAL 3 HOUR)`
  - `deleted_at IS NULL`
  - integration valid (`disabled=0`, `refresh_needed=0`, `in_between_steps=0`)
  - no matching `job_queue` row in `waiting/running`
- Enqueue with `run_at_utc=publish_date_utc`.

---

## 6) Instagram publishing (CFML component)

Create `InstagramProvider.cfc` with a `publish(integration, post)` function.

MVP behavior: single-image feed post using Facebook Graph API.

Inputs:
- `integration.internal_id` (IG business account id)
- `integration.token` (page access token)
- `post.content`
- `post.image_json[0].public_url` (must be public)

Steps:
1. Create media container:
   - `POST https://graph.facebook.com/v20.0/{igUserId}/media`
   - query/body:
     - `image_url=<public_url>`
     - `caption=<caption>`
     - `access_token=<token>`
   - parse `{ id: <container_id> }`
2. Poll container status until ready:
   - `GET https://graph.facebook.com/v20.0/{container_id}?fields=status_code&access_token=<token>`
   - wait ~30 seconds between polls; timeout after a reasonable period.
3. Publish:
   - `POST https://graph.facebook.com/v20.0/{igUserId}/media_publish?creation_id=<container_id>&access_token=<token>`
   - parse `{ id: <media_id> }`
4. Fetch permalink:
   - `GET https://graph.facebook.com/v20.0/{media_id}?fields=permalink&access_token=<token>`
   - parse `{ permalink: <url> }`
5. Return `{ release_id: media_id, release_url: permalink }`.

Error handling rules:
- If error indicates revoked/invalid token/session invalidated:
  - set `integrations.refresh_needed=1` and mark post `ERROR` with a human-readable message.
- If error indicates media expired/invalid URL/unsupported image:
  - mark post `ERROR` with a human-readable message.
- For transient “unknown error occurred”:
  - optionally retry a limited number of times before failing.

---

## 7) UI requirements (minimum viable)

Implement UI pages/components:
- **Connect Instagram**:
  - button calls `/api/integrations/instagram/auth-url` and redirects to OAuth.
  - callback exchanges `code` via `/api/integrations/instagram/connect`.
  - if response returns multiple accounts, show picker and call `/api/integrations/instagram/select-account`.
- **Composer**:
  - select connected Instagram integration
  - upload/select one image
  - choose date/time (local)
  - schedule post

---

## 8) Definition of done

- A user can authenticate and connect Instagram.
- If needed, the user can select which IG business account to use; integration is saved with `internal_id` and a publish-capable token.
- The user can schedule a post with an image + caption.
- A Lucee scheduled task publishes the post at the scheduled time.
- Post state is updated to `PUBLISHED` with a permalink.
- Repair tasks ensure missed posts and missing jobs are recovered.
