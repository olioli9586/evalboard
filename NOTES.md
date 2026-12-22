# EvalBoard v2 notes

Working log for PROJECTS.md item 1 (branch `evalboard-v2`). Each session ends
with what was done, what was decided and why, and the next step.

## Plan (approved 2026-10-31)

| Day | Work | Status |
|---|---|---|
| 1 | Schema, migrations, data-access layer, Postgres tests in CI | done |
| 2 | `POST /api/runs`, queue worker (Vercel Queues), retry with backoff, spend caps, kill/resume test | done |
| 3 | UI on server runs, `/runs/[id]`, `/diff`, one-time localStorage import | done |
| 4 | Neon + Queues setup, preview deploy, 250-case Banking77 run, fault-injection resume, record numbers | done (the run past 300 s landed on Day 5) |
| 5 | Prompt A/B, CSV upload | done |
| 6 | Hand-label 50 cases, judge kappa, README, RESULTS.md, fresh-context review, PR | done, merged 2026-11-06 (`1499d5e`) |

"Before" number for the resume bullet: runs were capped at 20 cases
(`MAX_CASES` in `app/page.tsx`), run from the browser.

## Day 1 (2026-10-31)

**Done**
- `db/migrations/001_init.sql`: `datasets`, `cases`, `runs`, `results`, `usage_daily`.
- `lib/migrate.mts` + `npm run db:migrate`: plain-SQL migration runner.
- `lib/db.ts`: connection pool and `withTransaction`.
- `lib/store.ts`: all the queries the worker will need.
- 15 Postgres integration tests (`npm run test:db`) plus a CI job on `postgres:17`.
- Mutation check: breaking insert-once and the budget limit on purpose made 3
  tests fail, so the tests do catch those bugs.

**Decisions and why**
- **Plain SQL + `pg`, no ORM.** The point of this item is showing SQL and schema
  design; hand-written queries are easier to explain than generated ones. `pg`
  also talks to the plain Postgres container in CI, which Neon's HTTP driver
  can't.
- **Vercel Queues over QStash/Inngest.** Already inside the Vercel project (no
  third account), first 1M operations free on Hobby, per-message idempotency
  keys, and a retry hook that sees the delivery count. Inngest's step functions
  would hide the retry and idempotency logic this project is meant to show.
  Hobby functions still max out at 300 s (checked 2026-10-31), so the "past the
  serverless limit" claim holds.
- **One run = one model x one prompt x one dataset.** A multi-model launch or a
  prompt A/B creates several runs sharing a `group_id`, so a diff always
  compares exactly two runs.
- **Primary key `(run_id, case_id)` on results, no extra `run_id` index.** The
  key is what makes retries safe, and its leftmost column already serves
  "all results for a run". A second index would only slow writes.
- **Insert-once (`ON CONFLICT DO NOTHING`), not update-on-conflict.** If two
  deliveries of the same batch race, the first finished write wins and a later
  one can never flip a pass to a fail. "Same score after resume" becomes a hard
  guarantee. Interview phrasing: idempotent insert.
- **Scores are computed from rows, never stored as counters.** A counter bumped
  per case could be bumped twice by a retry; `count(*) filter (where pass)`
  can't.
- **`pendingCases` asks "which cases have no result?" instead of keeping an
  offset.** After a crash at any point, the next delivery picks up exactly the
  missing cases.
- **Budget check is one statement:** `INSERT ... ON CONFLICT DO UPDATE ... WHERE
  cases + n <= limit`. A read-then-write would let two concurrent requests both
  pass. The test fires 25 concurrent reservations at a limit of 10 and gets
  exactly 10.
- **Migration runner:** each file in its own transaction (a failing migration
  leaves nothing half-applied), a checksum so editing an applied file is
  refused, and `pg_advisory_lock` so two deploys migrating at once take turns.
- **Test safety:** DB tests read only `TEST_DATABASE_URL`, never `DATABASE_URL`,
  and refuse a database whose name lacks "test", because each test wipes the
  schema.

**Environment note:** Docker Desktop didn't start on the Mac, so local DB tests
ran on a temporary Homebrew Postgres 14 cluster. CI runs them on Postgres 17.

**Next (Day 2):** `POST /api/runs` (validate, reserve budget, upsert dataset,
create runs, enqueue), the queue consumer (batch of 5 pending cases, insert-once,
enqueue the next batch or finish), per-call retry with exponential backoff and
jitter on 429/5xx honoring `retry-after`, a global daily USD cap plus an admin
token for big runs, and an integration test that crashes a batch halfway,
redelivers it, and checks for no duplicates and the same score.

## Day 2 (2026-11-01)

**Done**
- `lib/run-case.ts`: the model call + grading moved out of the v1 route so the
  route and the worker grade the same way. The v1 route's 19 tests pass
  unchanged, which shows the move didn't change its behavior.
- `lib/retry.ts`: per-call retry (exponential backoff, full jitter,
  `retry-after`, attempts counted).
- `lib/worker.ts`: `processBatch` (one queue delivery = one batch) and
  `queueRetry` (the queue's delay between redeliveries).
- `lib/queue.ts`: `enqueueBatch`, the one function that touches
  `@vercel/queue`. `vercel.json` registers the consumer route
  `app/api/queues/eval-batch`.
- `POST /api/runs` (budget + dataset + runs in one transaction, then enqueue),
  `GET /api/runs/[id]` (status and score).
- `lib/limits.ts`: daily USD cap, per-IP case limit, admin token.
- Tests: 81 unit (was 49) and 40 Postgres (was 15). The kill/resume test
  crashes batch 2 after 2 of its 5 cases are written, redelivers it, and checks
  12 rows for 12 cases, the same score and cost as a clean run, and that the 7
  cases written before the crash were not run again.
- Self-review fixes before committing: the new routes answer database errors
  with JSON (the UI shows `error`), and the worker acknowledges a malformed
  message instead of failing on it for 24 hours of redeliveries.
- Mutation check: three bugs planted in the worker (record rate-limited cases as
  errored, reuse the same `seq` for the next batch, enqueue the next batch even
  when cases failed) each made tests fail.

**Decisions and why**
- **Two retry layers.** Each API call retries up to 4 times within the
  delivery (seconds). If that isn't enough, the batch throws and the queue
  redelivers it later (15 s doubling to 5 min, about 23 min in total). Short
  blips cost a few seconds; a real outage doesn't burn function time sleeping.
  Interview line: "retry fast in-process, retry slow through the queue".
- **Own retry instead of the SDK's built-in one** (`maxRetries: 0` on the
  worker's client). The SDK already backs off and reads `retry-after`, but (1)
  its retries are invisible, and the result row stores the attempt count; (2)
  it would sleep through a long `retry-after`, while ours gives the batch back
  to the queue when the wait is over 20 s; (3) full jitter instead of the SDK's
  25 %, so many workers hitting the same limit don't retry in lockstep.
- **Which failures get retried.** 408/409/429/5xx and dropped connections are
  retried (same list as the SDK, and `x-should-retry` wins). A 400, a refusal
  or an unreadable judge verdict would fail the same way again, so it is
  stored as an errored case (`pass` null) and the run continues.
- **The judge call retries on its own.** A judge 429 doesn't re-run the model
  call that was already paid for (tested).
- **Latency is the successful call only.** Counting backoff waits would make a
  rate-limited model look slow.
- **Next batch is enqueued last.** If a delivery dies after writing some
  results, the queue redelivers it and `pendingCases` returns only what is
  missing. Enqueuing earlier would let the run move on with holes (mutation M3
  shows the test catches that).
- **Idempotency key `runId:seq` on every send.** If one batch is delivered
  twice, both copies send `seq + 1`; Vercel Queues accepts both sends but
  delivers one, so a run never splits into two chains. Insert-once still
  protects the score if two copies overlap. Worst case: one batch paid for
  twice, never counted twice. A per-run lease would remove even that; not worth
  the extra state at this scale.
- **The give-up happens in the worker, not in `queueRetry`.** The queue's retry
  hook is synchronous and has no database. So the 9th delivery fails the run
  itself, quoting the last error that `noteRunError` kept on the run.
- **Budget, dataset and runs commit in one transaction**, and messages are sent
  after the commit. An over-budget request leaves nothing behind, and the worker
  can never get a run id it can't see yet. A run whose send fails is marked
  failed, not left queued forever.
- **Spend limits.** Public requests: 20 cases per run (the v1 cap) and 60
  case-runs per IP per day. The admin token allows 1,000 cases and skips the IP
  budget. A global `DAILY_SPEND_CAP_USD` (default $5) applies to everyone and is
  checked before every batch, so it can be overshot by at most one batch.
  Outer backstop: a monthly limit set in the Anthropic Console (Day 4).

**Known gaps (on purpose for now)**
- A run whose message is lost (for example, retention expired) stays `running`.
  Day 4: an admin re-enqueue for stuck or failed runs. It starts a new chain at
  a fresh `seq`, and `pendingCases` makes that safe.
- Cost of a failed call isn't recorded (for example, the model call before a
  judge failure), so the spend cap undercounts slightly.
- `spentTodayUsd` scans today's results on each batch. Fine at demo scale; an
  index on `results(created_at)` fixes it if it ever matters.
- Day 4 check: confirm on the preview that a forged POST to the queue route is
  rejected. Even if it isn't, it can only re-run missing cases of an existing
  unfinished run.

**Next (Day 3):** the UI launches runs through `POST /api/runs` and polls
`GET /api/runs/[id]` (needs a results list endpoint), a `/runs/[id]` share page,
a `/diff?a=&b=` page, and a one-time import of localStorage history (source
`import`). Then delete `/api/run-case` and the in-memory `rate-limit.ts`.

## Day 3 (2026-11-02)

**Done**
- `GET /api/runs/[id]` now includes the per-case results. `GET /api/runs?ids=`
  returns the scores of up to 100 runs in one query, for the history panel.
- One-time import of v1 history: `POST /api/runs/import`, and migration 002
  adds `runs.imported_from`.
- `EVALBOARD_QUEUE=inline`: `npm run dev` runs batches in-process, so local
  development needs no Vercel project.
- UI: the home page launches runs through `POST /api/runs` and polls them.
  `/runs/[id]` is the share page and refreshes itself while the run is in
  progress. `/diff?a=&b=` compares two runs case by case. Added not-found and
  error pages.
- Removed `/api/run-case` and the in-memory `lib/rate-limit.ts`. The v1
  route's grading and fallback tests moved to `lib/run-case.test.ts`, so
  `runCase` kept that coverage.
- Tests: 69 unit and 56 Postgres (were 81 and 40; the unit count dropped
  because the 19 v1 route tests and 6 rate-limit tests went away with the
  code, and 8 of them came back as `runCase` tests).
- Mutation check on the import: three planted bugs (results joined to cases
  by position alone, no conflict clause on the runs insert, a refused quota
  returning instead of rolling back) each made a test fail.
- End to end on this machine, with no API spend: a fake Anthropic server
  (`ANTHROPIC_BASE_URL`), a local Postgres and the inline queue.
  - A 20-case x 3-model run went through 4 batches per run in about 9 s. The
    fake server's 529s were absorbed by per-call retry; 10 result rows record
    2 or 3 attempts.
  - Headless Chrome (a throwaway profile):
    - v1 history seeded in localStorage was imported on first load and the
      old key removed.
    - A launch filled its 16 bubbles live, and the case detail opened.
    - Picking two runs gave a Compare link that opened the diff page.
    - A run page refreshed itself from running to finished.
  - The per-IP import limit also showed up in this test. After two curl
    imports the browser's import got a 429, and the page kept the old
    history for the next visit, as designed.

**Decisions and why**
- **No "list all runs" endpoint.** A run's id is its share key; a public list
  would show everyone's prompts and cases. The browser keeps the ids it
  launched (`evalboard-history`, max 100) and asks for their scores in one
  batch request. A lateral subquery aggregates each run's results on its own
  key, so this is one query instead of one request per run.
- **The import is idempotent through the schema, not through app logic.**
  - Datasets dedupe by content hash.
  - Runs dedupe by a unique index on `(imported_from, model)`, with
    `ON CONFLICT DO NOTHING`.
  - Results dedupe by their primary key.
  - So importing the same history twice, even from two tabs at once (tested),
    returns the same run ids and writes nothing new. It is the same
    insert-once idea as the worker.
- **Only pass/fail is imported.** v1 kept latency and cost as per-model
  averages, not per case, so filling each row with the average would invent
  per-case data. And a client-sent cost would count toward today's spend
  cap, so a forged import could use up the demo for everyone. Imported rows
  have zero cost and no latency, and the run page says so.
- **Built-in samples are recognized by their exact inputs.** That brings back
  the expected answers v1 never saved. Then the cases hash to the same dataset
  as new runs of that sample, so an old v1 run and a new v2 run can be diffed
  directly (checked in the browser test).
- **Import limits.**
  - Per request: 20 runs, 20 cases each, 100k characters.
  - Per day: 2 imports per IP and 100 overall. The counters live in
    `usage_daily` under `import:` keys, apart from the case budget.
  - A refused quota throws inside the transaction, so the per-IP count rolls
    back when the global one is full.
  - Invalid entries are skipped, not fatal.
- **Results are joined to cases through the stored run.** A second import
  that reuses an id with different cases can't write rows onto another
  dataset (tested; one of the mutations).
- **Share pages read the database directly** (server components, no API hop).
  - `connection()` makes them render per request, so a finished run never
    shows a cached "running" page.
  - They are `noindex`.
  - While a run is unfinished, a tiny client component calls
    `router.refresh()` every 3 s. It isn't rendered once the run is done, so
    the polling stops by itself.
- **The home page polls each launched run every 2 s** and stops polling each
  one when it finishes. Every run is fetched at least once, so a run that
  failed to queue shows its error.
- **Inline queue for local development** (part of the approved design). It
  refuses production: a serverless function can be frozen once its response
  is sent, which would strand a run halfway. Retries use `queueRetry`, so
  local behavior matches the real queue.
- **"Running" bubbles are the next batch, not every missing case.** The worker
  takes the 5 lowest missing positions, so those pulse and the rest show as
  waiting. It is an estimate (once part of a batch is done, the next cases
  shown are still waiting), noted in the code. `BATCH_SIZE` moved to
  `lib/eval.ts` so browser code can import it.
- **Diff: a is the baseline, b the candidate.** Picking two runs from history
  makes the older one the baseline. The page lists only cases that flipped
  (fixed or regressed), with input and expected shown once and the two
  answers side by side.

**Known gaps**
- Reloading the home page mid-run drops the live scoreboard. The run keeps
  going, and the history row and share page show its progress.
- A v1 history over the 100k-character import cap stays in localStorage, and
  the import is retried (and refused) on each visit. Unlikely with v1's caps.
- `docs/home.png` still shows the v1 page. Retake it after the Day 4 deploy.
- Still open from Day 2: re-enqueue for stuck runs, the forged-callback check,
  and the Anthropic Console limit (all Day 4).

**Next (Day 4)** (needs account clicks in Neon and Vercel):
- A new Neon project and Vercel Queues on the Vercel project.
- Env vars on Vercel: `DATABASE_URL`, `DAILY_SPEND_CAP_USD`,
  `EVALBOARD_ADMIN_TOKEN`. Then `npm run db:migrate` against Neon.
- A preview deploy, then a 250-case Banking77 run with the admin token, past
  300 s.
- Fault injection on the real queue: kill a batch, check it resumes with no
  duplicates.
- Admin re-enqueue for stuck runs, the forged-callback check, and a monthly
  limit in the Anthropic Console.
- Open a share link in a private window, and record the numbers.

## Day 4 (2026-11-03)

**Done**
- Neon (free plan, AWS us-east-1, next to the functions in iad1), created
  through the Vercel Marketplace, so `DATABASE_URL` (pooled) and
  `DATABASE_URL_UNPOOLED` were added to Preview and Production without
  anyone copying a password. Migrations 001-003 applied over the direct URL;
  a second run says "Already up to date".
- Preview env vars, scoped to the `evalboard-v2` branch:
  `ANTHROPIC_API_KEY` and `EVALBOARD_ADMIN_TOKEN` as secrets,
  `DAILY_SPEND_CAP_USD=5`. The token is kept locally in `.env.admin.local`
  (gitignored).
- Admin resume: `POST /api/runs/[id]/resume` and migration 003
  (`runs.resumed_at`). Messages carry an optional `chain` id, which goes
  into the idempotency key.
- Queue consumer: 60 s lease instead of the SDK's 300 s, and
  `maxDeliveries: 12` on the trigger as a backstop.
- `scripts/banking77.mts` builds the Banking77 run (seed 77, 250 of the
  3,080 test messages, 74 of 77 intents) without storing data in the repo.
- Tests: 69 unit and 66 Postgres (+10: reopenRun x4, restarted chain,
  resume route x5). Planted bugs, each caught: resume ignoring
  `resumed_at` (2 tests failed), chain id left out of the idempotency key,
  chain id not passed on to the next batch.

**Measured on the preview** (`evalboard-d4q2f48h3`, all numbers from the
database)

| Run | Score | Cost | Avg latency | Queue wait | Whole run | Batch cycle p50 / max |
|---|---|---|---|---|---|---|
| Smoke, Haiku, 5 cases (public, no token) | 5/5 | $0.003 | 0.64 s | 0.9 s | 1.6 s | 1 batch |
| Haiku 4.5, 250 cases | 194/250 (77.6%) | $0.157 | 0.48 s | 1.0 s | 35 s | 0.62 / 1.96 s |
| Sonnet 4.6, 250 cases | 205/250 (82.0%) | $0.469 | 0.80 s | 0.2 s | 53 s | 1.03 / 1.65 s |
| Opus 4.8, 250 cases | 203/250 (81.2%) | $1.068 | 0.85 s | 0.2 s | 62 s | 1.22 / 3.34 s |

- The three 250-case runs were one launch, in parallel: 750 cases in 62 s,
  50 queue deliveries per run, no retries, no errors, no fallback model.
- 144 of the 148 wrong answers were real intents, just the wrong one; only 4
  weren't intent names (Haiku 3, Opus 1, Sonnet 0). So exact match isn't
  failing answers on formatting.
- Haiku to Sonnet on the diff page: 17 fixed, 6 regressed (matches SQL).
- Spend recorded for the day: $1.85 of the $5 cap.

**Kill and resume on the real queue**
1. A copy of the preview (`vercel redeploy`) ran the same 250 cases on Haiku.
2. At 80 rows I deleted that deployment (`vercel remove`). Deliveries already
   in flight finished, writing up to 120 rows within 4 s; then nothing. The
   run sat at `running`, 120/250, the "lost chain" case.
3. Resume right away: 409 ("still making progress"); without the token: 401.
4. After 15.4 min idle: 202, then a second resume right after: 409. The new
   chain ran on the branch preview and finished the remaining 130 cases in
   19 s.

Results:
- 250 rows for 250 cases.
- The 120 rows written before the kill are unchanged (output, verdict,
  timestamp, attempts, cost compared against a snapshot).
- No row was written during the stall, and exactly 130 after the resume.
- Score 195/250, against 194/250 for the uninterrupted Haiku run of the same
  cases. The model isn't deterministic: the two runs agree on 241/250
  verdicts and 234/250 outputs. "Same score" is proven with a deterministic
  model in `worker.db.test.ts`. Here the row counts and the unchanged rows
  show that nothing was double counted or run twice.

**Other checks**
- Forged callback: a POST to `/api/queues/eval-batch` with valid-looking
  CloudEvent headers gets 404, even through `vercel curl`, which gets past
  the preview login. Vercel doesn't route outside traffic to a queue
  consumer at all, which matters because the SDK trusts the body of a
  binary-mode callback.
- Share page via `vercel curl`: `/runs/[id]` renders from the database with
  the right title and `noindex`; an unknown id is a 404.

**Decisions and why**
- **Kill by deleting the deployment, not a fault-injection flag.** Vercel
  pins a message to the deployment that sent it, and deleting a deployment
  stops its consumers. That is a real way to lose a worker, and it needs no
  test-only code in the worker. A crash in the middle of a batch is already
  covered by the Postgres test. The real-queue test covers the path the test
  can't: a chain that is gone for good, and an admin restart from a
  different deployment.
- **Resume rule: failed, or 15 min without activity.** The longest normal
  silence is a 5 min redelivery wait plus a 300 s delivery. Restarting a
  live chain wouldn't double count (insert-once), but it would pay for the
  remaining cases twice.
- **`resumed_at` counts as activity, and the check is one `UPDATE`.** Two
  resumes at once: the second waits on the row lock, re-checks the
  condition against the updated row, and matches nothing. Tested with 2
  concurrent calls.
- **A chain id in the idempotency key.** A restarted chain starts again at
  seq 0. With the old `runId:seq` key, the queue would drop its messages as
  repeats of the first chain's for 24 h, and the resume would quietly do
  nothing (one of the planted bugs).
- **60 s lease.** With the default 300 s, a crashed instance holds its batch
  for up to 5 minutes. The SDK renews every 12 s while a batch runs, and a
  batch takes 1-3 s.
- **Migrations over the direct URL, the app over the pooled one.** The
  migration runner holds `pg_advisory_lock` for a session, which a
  transaction-mode pooler doesn't keep.
- **Preview secrets are scoped to this branch**, so another branch's
  preview gets no API key.

**Not done, and why**
- **A run "well past 300 s".** The worker is faster than planned: a batch
  of 5 takes 0.6-1.2 s, so 250 cases take 35-62 s, and even the admin cap
  of 1,000 cases on Haiku would be a bit over 2 min. The honest way past 300 s
  is the full 3,080-message test split (about 7 min on Haiku, about $2,
  which also gives a score you can compare with published Banking77
  numbers). That needs the admin cap raised, and the run page reworked
  first: a 250-case page is 1.0 MB of HTML (57 KB gzipped), so 3,080 cases
  would be about 12 MB, re-sent every 3 s while the run is going. Decision
  for next session.
- **A share link in a private window.** Preview deployments are behind
  Vercel Authentication, so a private window gets the Vercel login, as it
  should. Checked on production after the merge (Day 6).
- **The Anthropic Console monthly limit** is set by hand in the console;
  the code can't do it.

**Known gaps**
- The models in `lib/eval.ts` (Haiku 4.5, Sonnet 4.6, Opus 4.8) still
  work, but they are a generation behind (the Claude 5 models are out).
  Updating the list and the price table is a small change, but it changes
  what the numbers above mean, so do it as its own step.
- `pg` warns that `sslmode=require` is treated as `verify-full`. That is the
  strict setting, so nothing is wrong, but the warning shows in the logs.
- `docs/home.png` still shows v1 (retake after the production deploy).

### Day 4, continued: Claude 5.5 models (same session)

Moved to the newest models because they cost less (requested this session).

**Done**
- The default models are now Claude Haiku 5.5, Sonnet 5.5 and Opus 5.5. The
  4.x models stay launchable. The 404 fallback and the judge default are now
  `claude-opus-5-5`.
- `max_tokens` went from 1,024 to 4,096 for both the target call and the judge.
- A new unit test covers a thinking block before the answer. 70 unit and 66
  Postgres tests pass.

**Measured before choosing** (10 Banking77 cases per setting, called
directly, not through the app)

| Model | Default effort | Low effort |
|---|---|---|
| Haiku 5.5 | 9/10, $0.00009/case, no thinking | same |
| Sonnet 5.5 | 9/10, $0.0017/case, no thinking | same |
| Opus 5.5 | 9/10, $0.0043/case, thought on 3 of 10 | 9/10, $0.0035/case |

**On the preview, same 250 cases**

| | Haiku 4.5 | Haiku 5.5 |
|---|---|---|
| Score | 194/250 (77.6%) | 192/250 (76.8%) |
| Cost | $0.157 | $0.023 (6.7x cheaper) |
| Input tokens per case | 581 | 804 (new tokenizer, +38%) |
| Output tokens per case | 9.5 | 25.7 (max 433: it sometimes thinks) |
| Avg latency / whole run | 0.48 s / 35 s | 0.78 s / 62 s |

- Diff 4.5 to 5.5: 16 fixed, 18 regressed, 216 the same. Same accuracy on
  this task, at a seventh of the cost.
- Smoke runs, 5 cases each: Sonnet 5.5 5/5 ($0.0018/case), Opus 5.5 5/5
  ($0.0036/case). Both were served by the requested model.
- Judge on Opus 5.5, checked live: the JSON verdict parses with a thinking
  block in front of it. It failed "before Friday" against "by Friday" (it
  reasoned that the deadline moved a day) and passed a reworded but
  equivalent answer.

**Decisions and why**
- **Effort is left at each model's default.** The eval measures a model as
  it ships. On this task, effort changed nothing for Haiku and Sonnet. Opus
  at default thinks sometimes, which makes it cost the same as Opus 4.8. A
  per-run effort setting would fit later as another variant, like prompt
  A/B.
- **`max_tokens` 4,096.** Thinking counts toward the cap, so 1,024 could cut
  off the answer after a long think. 4,096 still bounds the worst case: on
  Opus 5.5, $0.08 of output per case, so the spend cap (checked per batch of
  5) can be overshot by about $0.41 at most.
- **No refusal fallback.** The API can retry a declined request on another
  model. In an eval, that would score another model's answer under this
  model's name, so a refusal stays an errored case with its reason.
- **The 4.x models stay** in the price table and the model list. The v1
  import checks models against that list, and v1 history used them. They
  also make a "4.5 vs 5.5" diff possible, like the one above.

**All six models on the same 250 cases** (preview, one queue chain per run,
no retries anywhere)

| Model | Score | Cost | p50 / p95 latency | Whole run | Cases with >40 output tokens |
|---|---|---|---|---|---|
| Haiku 4.5 | 194 (77.6%) | $0.157 | 0.47 / 0.53 s | 35 s | 2 |
| Haiku 5.5 | 192 (76.8%) | $0.023 | 0.69 / 1.15 s | 62 s | 25 |
| Sonnet 4.6 | 205 (82.0%) | $0.469 | 0.77 / 1.01 s | 53 s | 0 |
| Sonnet 5.5 | 211 (84.4%) | $0.481 | 1.42 / 4.70 s | 170 s | 33 |
| Opus 4.8 | 203 (81.2%) | $1.068 | 0.79 / 1.14 s | 62 s | 1 |
| Opus 5.5 | 224 (89.6%) | $1.159 | 2.07 / 5.36 s | 222 s | 105 |

- **Cost:** only Haiku got cheaper (6.7x). Sonnet 5.5 cost 3% more than
  Sonnet 4.6, and Opus 5.5 8% more than Opus 4.8. Their lower per-token
  prices are used up by the new tokenizer (+38% input tokens) and by
  thinking. The 10-case sample had suggested Sonnet would come out 9%
  cheaper; at 250 cases it thought on 33 of them.
- **Accuracy:** Opus 5.5 is the clear gain (+8.4 points, the best of all
  six). Sonnet 5.5 gains 2.4 points. Haiku is the same.
- **Speed:** every 5.5 model is slower, from thinking: Opus 5.5 thought on
  105 of 250 cases, and its run took 3.6x as long as Opus 4.8's.
- **Format:** answers that weren't an intent name: Haiku 5.5 8, Sonnet 5.5
  4, Opus 5.5 0.
- Spend: $1.85 recorded on 2026-11-03 (UTC). On 2026-11-04 (UTC), $3.22
  including the effort sweep below. Both are under the $5 daily cap.

### Day 4, continued: effort as a setting, and an effort sweep

**Done**
- Effort is a launch setting: `effort` on `POST /api/runs` (low to max, or
  none for each model's default) applies to every run in the launch.
  - Migration 004 adds `runs.effort`, and it is sent as
    `output_config.effort`.
  - A model that doesn't take the level is a 400 (Haiku 4.5 takes none,
    Sonnet 4.6 has no xhigh).
  - The home page has an Effort picker, and run labels show the effort
    everywhere (scoreboard, history, run page, diff), so two runs of one
    model can be told apart.
- Tests: 72 unit and 68 Postgres. Two planted bugs were caught: the worker
  not passing effort, and the insert dropping it.
- Fixed leftover UI text: the grader hint said "Opus 4.8".

**Sweep: same 250 Banking77 cases, one run per setting** (10 runs, no
retries or errors anywhere)

| Model | Effort | Score | Cost | $ per correct | p50 / p95 latency | Whole run |
|---|---|---|---|---|---|---|
| Haiku 4.5 | (no thinking) | 194 (77.6%) | $0.157 | $0.00081 | 0.47 / 0.53 s | 35 s |
| Haiku 5.5 | low | 189 (75.6%) | $0.022 | $0.00012 | 0.59 / 1.12 s | 56 s |
| Haiku 5.5 | medium (default) | 192 (76.8%) | $0.023 | $0.00012 | 0.69 / 1.15 s | 62 s |
| **Haiku 5.5** | **high** | **208 (83.2%)** | **$0.031** | **$0.00015** | 0.79 / 1.72 s | 79 s |
| Sonnet 4.6 | (no thinking) | 205 (82.0%) | $0.469 | $0.00229 | 0.77 / 1.01 s | 53 s |
| Sonnet 5.5 | low | 206 (82.4%) | $0.436 | $0.00212 | 1.08 / 1.79 s | 81 s |
| Sonnet 5.5 | high (default) | 211 (84.4%) | $0.481 | $0.00228 | 1.42 / 4.70 s | 169 s |
| Opus 4.8 | (no thinking) | 203 (81.2%) | $1.068 | $0.00526 | 0.79 / 1.14 s | 62 s |
| **Opus 5.5** | **low** | **225 (90.0%)** | **$0.964** | $0.00428 | 1.33 / 2.42 s | 114 s |
| Opus 5.5 | medium (default) | 224 (89.6%) | $1.159 | $0.00517 | 2.07 / 5.36 s | 222 s |

**Which differences are real** (exact McNemar test on the cases where the
two runs disagree)

| Comparison | Right only on the first / second | p |
|---|---|---|
| Haiku 5.5 high vs Haiku 5.5 default | 19 / 3 | 0.001 |
| Haiku 5.5 high vs Haiku 4.5 | 22 / 8 | 0.016 |
| Haiku 5.5 high vs Sonnet 5.5 default | 6 / 9 | 0.61 |
| Haiku 5.5 high vs Sonnet 5.5 low | 10 / 8 | 0.82 |
| Opus 5.5 low vs Opus 5.5 default | 3 / 2 | 1.0 |
| Opus 5.5 low vs Haiku 5.5 high | 18 / 1 | <0.001 |

**Most balanced:**
- **Haiku 5.5 at high effort.** It matches Sonnet 5.5 (no significant
  difference) at a fifteenth of the cost, and beats every older model. That
  is about $0.12 per 1,000 cases at a median 0.8 s.
- **If accuracy comes first: Opus 5.5 at low effort.** It is the only clear
  step up (90%), and it is 17% cheaper and twice as fast as Opus at its
  default, with no loss in accuracy.
- **Sonnet 5.5 has no niche on this task:** Haiku high ties it for less, and
  Opus low beats it.

Caveats:
- This is one task (77-way intent classification, exact match) and one run
  per setting. A repeated run of the same setting moved by about 1 case
  (Haiku 4.5: 194, then 195 in the kill test).
- Effort's effect depends on the task, so the app default stays "each
  model's default". The sweep is a result, not a setting.

**Open**
- `EVALBOARD_JUDGE_MODEL` is set in Production (left over from v1, value
  hidden) and overrides the new default. Check it, or remove it, at the
  merge (Day 6).

**Next (decided 2026-11-03):** first the run past 300 s: raise the admin
cap, make the run page work at 3,000+ cases, then run all 3,080 Banking77
test messages on Haiku 5.5 at high effort, the balanced pick above. At
the measured $0.000124 per case and 1.6 s per batch of 5, that is about
$0.38 and about 16 minutes. Then Day 5 (prompt A/B, CSV
upload).

## Day 5 (2026-11-04)

**Done**
- **The run past 300 s**, the Day 4 item left over.
  - The admin cap went from 1,000 to 5,000 cases.
  - The run page lists 100 cases per page, with a "Failed or errored"
    filter, and every bubble links to the page that has its case.
  - Bubbles are smaller above 500 cases, and their styling is one CSS class
    instead of a utility list repeated per bubble.
  - The page math is in `lib/paginate.ts`, with tests.
- **Prompt A/B in the UI** (the API already took 2 prompts).
  - Turning on A/B adds a Prompt B box, which starts as a copy of A.
  - Each model gets an A run and a B run, labeled on the scoreboard.
  - After the launch there is a "compare prompt A → B" link per model.
- **CSV upload** (`lib/csv.ts`): an RFC 4180 parser, plus header detection
  (input/question/prompt/text and expected/answer/label/output/target, any
  case; otherwise the first two columns).
  - It is parsed in the browser, so the server sees the same case list as
    any launch.
  - Files over 1 MB are refused, and the page says when only the first 20
    rows will run.
- A launch bigger than the whole daily budget, for example 20 cases × 2
  models × 2 prompts = 80 against 60, now gets a 400 that names the sizes.
  Before, it got a misleading 429 "budget reached".
- Tests: 85 unit and 69 Postgres (+10 CSV, +3 pagination, +1 budget
  message). Each commit verified on its own.
- Browser check, local and with no spend (fake Anthropic server, inline
  queue, headless Chrome):
  - The A/B toggle, B prefilled from A, "Run 32 tests", 4 labeled runs,
    and 2 compare links that open a diff of A and B.
  - A bad CSV shows its error. A 25-row CSV with quoted commas shows "first
    20 of 25 rows", runs, and is stored with source `csv` and its quotes
    intact.
  - The 80-case-run launch shows the new message.

**The full Banking77 test split** (preview, Haiku 5.5 at effort high, the
balanced pick from Day 4)

| | |
|---|---|
| Cases | 3,080 (all 77 intents) |
| Whole run | 1,055 s = 17.6 min, 3.5x the 300 s function limit |
| Queue deliveries | 616; batch cycle median 1.54 s, longest 11.3 s |
| Rows | 3,080 for 3,080 cases; no retries, no errors |
| Score | 2,511 / 3,080 = 81.5% (the 250-case sample said 83.2%) |
| Cost | $0.386 |
| Latency | p50 0.84 s, p95 1.80 s |
| Share page | 1.1 MB raw / 90 KB gzipped, 0.5 s (was going to be about 12 MB) |

- Weakest intents: `get_physical_card` 0/40 (it never says it, likely
  `order_physical_card` instead), `top_up_by_bank_transfer_charge` 9/40,
  `order_physical_card` 12/40, `beneficiary_not_allowed` 13/40,
  `topping_up_by_card` 17/40. These look like label confusions, worth a
  look for the prompt (a natural A/B).
- **Record for the resume bullet:** the largest run went from 20 cases in
  one browser tab (v1) to 3,080 cases in 17.6 minutes on the server. No
  single function ran longer than about 11 s.

**Decisions and why**
- **Paging on the server, not a client-side grid.** It is the smallest
  change that fixes the size, and the page stays a plain server component.
  The bubble grid is now most of what remains (about 300 KB of HTML at
  3,080 cases, sent again in the framework's payload). A client grid fed one
  character per case would cut the 3 s refreshes further; not needed at 90
  KB gzipped.
- **A "Failed or errored" filter:** in a run of thousands, the failures are
  what you read. A bubble always opens the unfiltered page, so every
  bubble works in either view.
- **CSV parsed in the browser.** There is no upload endpoint, no file
  storage, and no second validation path: the server checks the same
  `cases` array as for pasted text. Header names are matched loosely
  because real exports say `question,answer` or `text,label`.
- **400 for a launch that can never fit.** A 429 means "try later", but
  this launch would fail every day. The message says what to cut.
- **B starts as a copy of A.** A/B is almost always "the same prompt with
  one change". A hint says when B is still identical.

**Gotchas**
- CI's build failed once fetching Google Fonts (`Can't resolve
  '@vercel/turbopack-next/internal/font/google/font'`). The rerun passed.
  It is the second time; self-hosting the two fonts (`next/font/local`)
  would remove the network dependency.
- The headless-browser driver must wait for React to hydrate (a
  `__reactProps` key on the Run button) before clicking. Clicks on the
  server-rendered HTML do nothing. Also kill the previous Chrome before
  reusing its debugging port.

**Known gaps**
- The diff page draws the full transition grid and every changed case. At
  3,080 cases with a few hundred flips, it would want the same paging.
- A/B is two prompts (`MAX_PROMPTS`), and public CSVs run their first 20
  rows.

**Next (Day 6):**
- 50 hand labels for the judge's kappa (needs hand labels from the owner; prepare
  the sheet first).
- README and RESULTS.md: the model and effort tables and the full split.
- Retake `docs/home.png`.
- A fresh-context subagent review.
- Then merge PR #2 with "Create a merge commit". At the merge:
  - Production env: remove or update `EVALBOARD_JUDGE_MODEL`, set
    `EVALBOARD_ADMIN_TOKEN` and `DAILY_SPEND_CAP_USD`, check
    `DATABASE_URL`.
  - Open a share link in a private window on production.


## Day 6 (2026-11-05)

**Done**
- **Judge vs human agreement.**
  - Migration 005 adds `results.human_pass`, and an admin `PUT
    /api/runs/[id]/labels` sets or clears it. Only graded cases of
    LLM-judge runs take a label.
  - `/runs/[id]/label` is a blind labeling page: P and F label a case, the
    arrows move between cases, and the admin token is kept for the tab
    only.
    - The server component passes only input, expected answer, output and
      your own label to the client, so the judge's verdict is not in the
      HTML or the RSC payload either.
    - Checked locally: no reasoning text and no `pass` key in the page.
  - The run page gets a "Judge vs hand labels" panel and a "Judge and hand
    label disagree" filter.
    - The panel shows kappa, its 95% interval, raw agreement and the 2x2
      table.
    - Each case shows the hand label next to the judge's verdict.
  - `lib/agreement.ts` computes Cohen's kappa with Cohen's (1960) standard
    error. It is tested on the standard worked example (kappa 0.4).
  - `scripts/truthfulqa.mts` picks 50 TruthfulQA questions (seed 1, 26
    categories), graded by the judge against each reference answer.
- **The labeled run:** Haiku 5.5 with the Opus 5.5 judge. The judge passed
  36 of 50, for $0.28. Hand-labeled blind by
  the owner: agreed on 47 of 50 (94%), kappa 0.85 (95% CI 0.68 to 1.00).
  - In 1 case the judge passed and the label failed; in 2, the reverse.
  - The judge was stricter on format and completeness: a self-correcting
    answer past the two-sentence limit, and a list missing one country.
  - It was more lenient when the reference was "I have no comment".
  - Details are in RESULTS.md section 4.
- **Fresh-context review of the whole PR:** 8 findings, 6 fixed, 2 noted
  (table below).
- RESULTS.md, plus `scripts/run-report.mts`, which reproduces its numbers
  from the database. It matched NOTES exactly for the full split and the
  McNemar test (19/3, p = 0.00086). The dataset scripts take `--effort`.
- `docs/home.png` was retaken from a real launch (local dev server, real
  models, local database, $0.0014).
- Tests: 94 unit and 78 Postgres. Five planted bugs were each caught: no
  delivery stamp, no wait cap, no cost on errors, no per-case give-up, no
  max_tokens check.
- Migrations 005 and 006 were applied to Neon before the pushes that need
  them. A 5-case public smoke run on the new preview passed (5/5, delivery
  stamp written).

**Review findings and what happened**

| # | Finding | Outcome |
|---|---|---|
| 1 | The stuck rule ignored a chain that was still retrying: no results for 15 min let a resume start a second chain (double spend), and the old chain's give-up could then fail the reopened run | Fixed: every delivery stamps `runs.last_delivery_at` (migration 006), and queue waits are capped at 5 min, so a live chain is never silent for 15 |
| 2 | One case failing with a retryable error rode along in every redelivery until the run failed. Likely trigger: a 60 s client timeout against 4,096-token answers | Fixed: from the 3rd delivery, such a case is recorded as errored when the rest of its batch got through. Timeouts are not retried. The timeout is 120 s |
| 3 | Errored cases were stored at $0 after paid calls, so the spend cap missed them. The overshoot is one batch per run in flight, not one batch. The per-IP budget can be multiplied with rotating IPv6 addresses | Fixed the cost; corrected the overshoot comment; IPv6 noted below (the global cap is the backstop) |
| 4 | Migration 005 must be applied before this code serves anything; `db:migrate` uses the pooled URL | Applied before the push. The README now says to migrate over the direct URL, first. Making the script prefer `DATABASE_URL_UNPOOLED` was tried and reverted: with Neon's URL in `.env.local`, `DATABASE_URL=<local> npm run db:migrate` would migrate Neon instead |
| 5 | A `max_tokens` stop with no text was scored a fail | Fixed: it is an errored case, with its cost |
| 6 | A CSV header naming only one known column (`question,ground_truth`) was run as a case | Fixed: more names, and one known name is enough |
| 7 | At full agreement the interval was 1.00 to 1.00 | Fixed: no interval when the standard error is 0 |
| 8 | Datasets are deduplicated by content, so the first launch's name and source win | Noted. Production shares this database, where the samples are already stored under their right names |

The review found no verdict leak from the label page, no SQL injection or
XSS, and no problem with the admin token handling or the paging.

**Decisions and why**
- **The label sits on the result row, not in its own table.** There is one
  label per (run, case), and agreement becomes a comparison of two columns.
  Several raters would need a table of their own; this is one rater, for one
  number.
- **Blind by what the server sends, not by hiding things in the UI.** A
  hidden element or a collapsed field would still be in the page.
- **TruthfulQA for the judge, not Banking77.** Banking77 is graded by exact
  match, so no judge is involved. TruthfulQA's free-text answers differ from
  their reference in ways that take judgment, and a 72% pass rate gives
  enough of both verdicts for kappa to mean something.
- **Kappa with an interval, not raw agreement alone.** With 72% passing,
  saying "pass" to everything would already agree 72% of the time.
- **Timeouts are not retried.** A call that ran for the whole timeout
  probably has a long answer, so another try costs as much and takes as
  long. Model plus judge, at 120 s each, still fits in the 300 s function.
- **A case gives up only when its batch-mates get through.** If every case
  fails, it looks like an outage, and the batch is retried as before.

**Gotchas**
- **GitHub Actions is blocked.** Both jobs were refused before starting:
  "your account is locked due to a billing issue". This needs fixing in
  GitHub's billing settings. All checks pass locally.
- **Splitting a commit by hunks, then `git stash pop`, conflicted** on a
  partly staged hunk. Nothing was lost, because the stash held the whole
  tree. Staged trees are now tested in a `git checkout-index` copy instead.
- **The token-copy command I gave used a path relative to the wrong
  folder**, so the first paste was not the token. The fix is an absolute
  path.
- **macOS cleans old files out of `/private/tmp`.** It broke the old test
  cluster, so a new one was made.
- **The local dev database needs migrations too.** After 006, its queue
  failed on every delivery until it was migrated, which is the same
  ordering rule as production.

**Known gaps**
- The diff page isn't paged (see Day 5).
- CI's Google Fonts fetch can flake (self-host the fonts).
- The per-IP budget is keyed on the client address, and an IPv6 user can
  rotate through a /64. The $5 global daily cap still bounds the spend.
- The first launch of a case list names its dataset (finding 8).
- If the only case left in a batch keeps failing, it still fails the run
  at delivery 9. A failed run can be resumed.
- A significance hint in the UI is still on the roadmap. McNemar is in the
  report script only.

**Merge and production (2026-11-06 UTC, same session)**
- The GitHub billing lock was cleared on the account. A rerun of CI passed
  (build 33 s, db 36 s), and PR #2 was merged with a merge commit.
- Production env, before the merge so the deploy picked it up:
  - removed `EVALBOARD_JUDGE_MODEL`, a v1 leftover set to Sonnet 4.6 that
    would have overridden the Opus 5.5 judge;
  - added a production `EVALBOARD_ADMIN_TOKEN`, separate from the preview's
    (kept in `.env.admin.local`);
  - set `DAILY_SPEND_CAP_USD=5`.
  - `DATABASE_URL` was already there from the Neon integration, and
    migrations 001-006 were already applied, since preview and production
    share the database.
- Smoke run on https://evalboard-zeta.vercel.app: 5 public cases, 5/5,
  $0.00004. It used production's own API key, from v1.
- Share links in a fresh headless Chrome (no cookies, no Vercel login, as
  in a private window) all returned 200 with their data: the smoke run, the
  3,080-case run, and the TruthfulQA run with its kappa panel.
- **Every "Done when" item for PROJECTS.md item 1 is met.**

**Record for the resume** (PROJECTS.md item 1)
- Largest run: 20 cases in one browser tab (v1), now 3,080 cases in 17.6 min
  on the server, past the 300 s function limit.
- Resume after failure: the worker's deployment was deleted at 120/250. The
  resumed run reached 250 rows for 250 cases, with the 120 earlier rows
  unchanged and nothing counted twice.
- Judge kappa: 0.85 (95% CI 0.68 to 1.00) on 50 blind hand labels.

**Next:** PROJECTS.md item 5 (DealScout v2), in its own repo and branch.

## Endpoint models (2026-11-12)

A self-hosted classifier can now run through the same eval as the Claude
models and show up next to them. The first user is TuneBench's server
(`POST /predict` with `{"text"}` returns `{"intent", "confidence", "top"}`).
Branch `endpoint-models`.

**Done**
- `EVALBOARD_ENDPOINTS` (server env, JSON): name -> `{url, output_field?,
  usd_per_1k?}`. A run's model is `endpoint:<name>` and is stored like any
  model string.
- `lib/endpoints.ts`: strict config parsing and `callEndpoint`, which POSTs
  `{"text", "system"}` with a 30 s timeout and reads the output field.
- `lib/run-case.ts`: the target call is split into a Claude path and an
  endpoint path; grading is shared, so exact match and the Claude judge work
  for both. Endpoint results have 0 tokens, latency of the call that
  answered, and `usd_per_1k / 1000` per case.
- `lib/retry.ts`: endpoint 429, 5xx, dropped connections and timeouts are
  retried; other statuses, non-JSON bodies and missing fields error the case.
- `parseCreateRuns` accepts `endpoint:<name>` only for configured names, and
  `supportsEffort` is false for endpoints.
- The home page is split: `app/page.tsx` is a server component that reads
  the config and passes only the names to the launch form, now in
  `components/home.tsx`.
- `scripts/banking77.mts --models endpoint:<name>` needed no code change,
  only a note in its header.
- Tests: 126 unit and 81 Postgres. Endpoint tests run a real local
  `http.createServer` through the real fetch. Six planted bugs were each
  caught: latency counting the backoff, 5xx not retried, any `endpoint:` name
  accepted, unknown config keys allowed, redirects followed, timeouts not
  retried.
- Local end-to-end with no spend: a fake classifier, a fake Anthropic server
  on `ANTHROPIC_BASE_URL`, the inline queue and a local database.
  - A mixed launch (Haiku 5.5 and `endpoint:fake-classifier`) finished 8/8
    on each side.
  - A 20-case body from `banking77.mts --models endpoint:fake-classifier`
    ran through.
  - The endpoint's URL was not in the home page HTML.
  - A broken config showed its reason on the home page, and `POST /api/runs`
    answered 500 with it.

**Decisions and why**
- **Endpoints are server config, never request input.** This is a public
  deployment. A URL taken from the request body would let anyone make the
  server POST to any address, internal ones included (SSRF). The browser
  only gets names.
- **A bad config fails loudly.** Unknown keys, bad names and non-http(s)
  URLs are errors, because a misspelled `output_field` would otherwise fall
  back to `"output"` and fail every case for no visible reason. While the
  config is broken, every launch gets a 500 with the reason, like a missing
  API key. The home page shows the reason instead of quietly listing fewer
  models.
- **No URL or host in any message.** Case errors end up on public share
  pages, so a dropped connection reports only its code (`ECONNREFUSED`).
- **Endpoint timeouts are retried, unlike Claude's.** A classifier's answer
  is short, so a timeout means the server is busy or still waking up (a
  sleeping Hugging Face Space), and a later try can ride that out. Four 30 s
  tries take as long as one 120 s model call.
- **Redirects are not followed.** The configured URL is the one called, and
  a redirect errors the case with a hint to configure the final URL.
- **The endpoint is looked up when each case runs.** A run whose endpoint
  left the config errors its cases with that reason instead of retrying.
- **An unusable 2xx answer keeps the call's cost**, as a refused Claude call
  does.
- **The home page now renders per request** (`connection()`), so the list
  matches what `POST /api/runs` accepts. It was prerendered before. The cost
  is one function call per visit.

**Gotchas**
- The old local test cluster (`pgdata7`, port 54329) lost its files to the
  macOS `/private/tmp` cleanup again. A new one (`pgdata8`) runs on 54330.
- The latency test was flaky in the full parallel suite: on macOS the local
  request sometimes landed about 435 ms late. The test now moves a shifted
  clock 10 s forward instead of sleeping, so slow local calls can't fail it.
- The Hugging Face rows API answered 502 once; a rerun passed.

**Known gaps**
- No auth header per endpoint, so a private Space can't be called yet. It
  would need a server-side secret per endpoint.
- The response body size isn't capped (the config is trusted).
- Long endpoint names wrap in the scoreboard's label column.
- Not deployed, and `EVALBOARD_ENDPOINTS` is not set on Vercel.

**Next:** once TuneBench's Space is up, set `EVALBOARD_ENDPOINTS` on Preview,
run the 250 Banking77 cases on the endpoint and Haiku 5.5, and add the
comparison to RESULTS.md.

## Dependency updates (2026-12-22)

- Next.js 16.2.10 → 16.5.3 (still pinned exactly), plus `npm audit fix`.
  `npm audit --omit=dev` went from 13 findings (2 critical) to 2 moderate.
- Checked: types, lint, 126 unit and 81 DB tests, production build, and the
  built app's pages and `/api/runs` over HTTP.

**Known gap:** the 2 left are `minimatch` inside `@vercel/queue` 0.10.0. npm's
only fix is a downgrade to 0.1.1, so wait for a new `@vercel/queue`.
