# Demo Launch To-Do

**Goal:** put Braq Connect online so the client can see it working end to end. This is **not** the
launch to real users yet. Items that only matter for real users are listed at the bottom under
"Before real users".

Full reference: [DEPLOYMENT.md](DEPLOYMENT.md) and [PRODUCTION_READINESS.md](PRODUCTION_READINESS.md).

---

## 0. Decisions (make these first)

- [ ] **Database:** use a **new, separate Supabase project for the demo** (recommended). The demo
      data stays apart from the live database, and you can wipe it freely. The alternative is to
      reuse the existing live database.
- [ ] **WhatsApp number:** use Meta's **free test number** (it can message up to 5 phone numbers
      you register, which is enough for a demo), or the real business number. A Meta app's webhook
      points to one URL only, so if anything else uses the real number, use the test number.
- [ ] **Hosting:** choose where the API runs (e.g. Render, Railway, a VPS) and where the dashboard
      runs (any static host: Render static site, Netlify, Vercel, Cloudflare Pages).
- [ ] **Domains:** decide the two HTTPS addresses, e.g. `api.<domain>` and `app.<domain>`. The
      hosts' free subdomains are fine for a demo.

## 1. Security clean-up (do even for a demo)

- [ ] Rotate the unnamed key on **line 39 of `backend/.env`** with its provider, then delete the line.
- [ ] Never copy `backend/.env` to the server as it is. It points at the live database. Enter the
      values in the hosting platform's environment settings instead.

## 2. Database (demo Supabase project)

- [ ] Create the Supabase project (choose an EU region, like the existing one).
- [ ] Copy the **transaction pooler** URL (port 6543) for `DATABASE_URL`.
- [ ] Copy the **session pooler** URL (port 5432) for `DATABASE_DIRECT_URL`.
- [ ] Download the **SSL CA certificate** (Project Settings → Database → SSL configuration) for `DB_SSL_CA`.
- [ ] Run the migrations **on the host**, not from your PC (your PC's `.env` is the live
      database). Set `npm run migrate` as the platform's pre-deploy or release command.
- [ ] Create the first admin once from the host's shell:
      `SEED_ADMIN_NAME=… SEED_ADMIN_EMAIL=… SEED_ADMIN_PASSWORD='<12+ chars>' npm run seed`

## 3. Meta / WhatsApp

- [ ] Copy the real **App Secret** into `META_APP_SECRET`. The current `.env` still has the
      `your_…` placeholder, and the API will not start in production without it.
- [ ] Get a **permanent system-user token** (`META_WHATSAPP_TOKEN`) and the phone number id
      (`META_PHONE_NUMBER_ID`) for the number chosen in step 0.
- [ ] Pick a new `META_WEBHOOK_VERIFY_TOKEN`. It must not be `braquni_verify`.
- [ ] After the API is up, set the webhook to `https://<api>/webhook` with that verify token and
      subscribe to **messages**.
- [ ] If you use the test number, register the client's phone and your team's phones as recipients.

## 4. API host: environment variables

- [ ] `NODE_ENV=production`
- [ ] `DATABASE_URL`, `DATABASE_DIRECT_URL`, `DB_SSL_MODE=verify`, `DB_SSL_CA`
- [ ] `META_APP_SECRET`, `META_WHATSAPP_TOKEN`, `META_PHONE_NUMBER_ID`, `META_WEBHOOK_VERIFY_TOKEN`
- [ ] `JWT_SECRET`: a new random value of at least 32 characters, not the one in your local `.env`
- [ ] `GEMINI_API_KEY`, `RESEND_API_KEY`
- [ ] `DASHBOARD_BASE_URL=https://<dashboard>` and `API_BASE_URL=https://<api>`
- [ ] `TRUST_PROXY=1`
- [ ] Email for the demo: keep `FROM_EMAIL=onboarding@resend.dev` and set
      `NOTIFICATION_OVERRIDE_EMAIL` to your team's inbox, so every staff email lands there.
- [ ] Start command `npm start`, health check `/health`, shutdown grace period above 30 s.
- [ ] Deploy, then read the start-up log. If anything is missing it says "Unsafe production
      configuration" and lists it. Fix until it starts cleanly and shows `ssl: verified`.

## 5. Dashboard (frontend)

- [ ] Build with the API address: `VITE_API_BASE_URL=https://<api>/api npm run dashboard:build`
- [ ] Publish `frontend/dist` on the static host.
- [ ] Turn on the SPA fallback so every unknown path serves `index.html`.
- [ ] Open the dashboard and sign in as the admin.

## 6. Demo data (entered through the dashboard)

The seed scripts refuse any Supabase database, so enter this through the dashboard.

- [ ] Change the admin password after the first sign-in.
- [ ] Create staff accounts: at least one consultant and one manager, using emails you can open.
- [ ] Add products with **realistic prices**. An item priced R 0 is quoted at R 0.00.
- [ ] Add the school catalogue and school prices you want to show.

## 7. Dry run (before the client sees it)

Use a phone that has messaged the number **in the last 24 hours**. Templates are not set up, so
messages to anyone silent for longer are not delivered.

- [ ] `https://<api>/health` returns `{"status":"ok"}`.
- [ ] Send "Hi" on WhatsApp and get the bot's reply.
- [ ] Request a quote and receive the quote PDF.
- [ ] Accept the quote. The order appears in the dashboard.
- [ ] Record the deposit. The client gets the payment message.
- [ ] Upload a proof. The client approves it on WhatsApp.
- [ ] Move the order through production to collection. The client gets each stage update.
- [ ] Log a complaint and resolve it.
- [ ] A staff member takes over a chat, replies, and hands it back.
- [ ] Staff notification emails arrive in the override inbox.

## 8. Demo day

- [ ] Write a short script: who plays the client, which phone, which order and school.
- [ ] Message the number from the demo phone shortly before the demo, so the 24-hour window is open.
- [ ] Record a backup screen video of the dry run in case the network fails.
- [ ] Clear old test orders, or start from a clean set, so the dashboard looks tidy.

---

## Before real users (not needed for the demo)

- [ ] Register the 7 WhatsApp templates and set `WHATSAPP_TEMPLATES`. Without them, messages to
      clients silent for more than 24 hours are not delivered.
- [ ] Verify the email domain in Resend, set a real `FROM_EMAIL`, and remove `NOTIFICATION_OVERRIDE_EMAIL`.
- [ ] Turn on Supabase backups or point-in-time recovery, and test a restore.
- [ ] If you go live on the existing database: apply migrations 0011–0014, check the guarded
      indexes and constraints, remove demo staff (`thabo@braquni.com`), and confirm there are no R 0 products.
- [ ] Load the real catalogue and prices.
- [ ] Run a pilot with a few real clients end to end.
- [ ] Get the business owner's sign-off on the open rules in [BUSINESS_RULES.md](BUSINESS_RULES.md).
      For example, payments can't be voided or refunded in the app.
- [ ] Set up monitoring and alerts for errors and dead-lettered jobs.
