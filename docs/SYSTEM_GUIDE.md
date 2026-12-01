# Braq Connect: The Complete Guide

What the system does, how each person uses it, how it works underneath, and what still has to happen
before it goes live. Section 8 is the go-live checklist.

---

## 1. The system in one paragraph

Braq Connect is Braq Uni's sales and service desk on WhatsApp. Customers chat with a WhatsApp
assistant (the "bot") on Braq Uni's number. Through it they can:

- see school uniforms and prices
- ask questions in plain language
- get quotes and place orders
- approve design proofs
- track orders and report problems

Behind the bot, Braq Uni's staff use a web dashboard to price quotes, record payments, move orders
through production, talk to customers directly, and handle complaints. A background worker sends every
WhatsApp message and email, chases unclaimed work, and expires old quotes. Everything is stored in one
PostgreSQL database (hosted on Supabase).

---

## 2. Who uses it

| Person | Uses | What they do |
|---|---|---|
| **Parent** (retail client) | WhatsApp | Buys a few school-uniform items: looks up their school, checks sizes and prices, orders, tracks. |
| **Bulk client** (school, company, hotel, church, security firm, government, reseller) | WhatsApp | Orders in volume, usually branded: requests quotes, accepts them, sends a purchase order, approves design proofs, pays deposits and balances. |
| **Consultant** | Dashboard | Day-to-day work: answers chats, prices quotes, creates orders, records payments, sends proofs, moves production along, resolves complaints. |
| **Manager** | Dashboard | Everything a consultant does, plus overriding order rules (with a reason), broadcasts, analytics, product prices, purchase orders and account terms. |
| **Admin** | Dashboard | Everything a manager does, plus staff accounts. |

Customers never log in. WhatsApp is their whole interface, and their phone number is their identity.

---

## 3. The customer's journey (WhatsApp)

### 3.1 First contact

1. The customer sends anything to the Braq Uni number.
2. The system creates (or finds) their **client record** from the phone number and keeps their WhatsApp
   profile name.
3. If it's after hours (Mon–Fri 8:00–17:00 and Sat 8:00–13:00 are open, Sundays and public holidays
   closed) or the business is in "busy mode", the customer is told up front that a person will reply
   once the team is in.
4. The customer gets the **main menu**:

```
1  School uniforms (parents)        5  Track my order
2  Bulk orders (schools/companies)  6  Report a problem
3  Get a quote                      7  Store hours & location
4  Place an order                   9  Talk to a person
Reply 0 any time for this menu.
```

Customers don't have to use numbers. They can type normally ("do you have grey trousers in size
12?", "I need 50 golf shirts with our logo"). AI works out what they want and either answers or sends
them into the right flow. If the AI can't answer, the question goes to a consultant.

**Universal shortcuts:** `0` or "menu" goes back to the menu, "back" goes up one level, and `9` or
"agent" asks for a person. While the bot is collecting an answer (say, "how many?"), a bare number
is treated as the answer, not as a shortcut.

**Registration:** before a quote or order, the bot needs the customer's name and school or company
(and, for orders, collection or a delivery address). It asks only for what's missing, all in one
message. It remembers what the customer originally asked for and carries on with it afterwards.

### 3.2 Parent: school uniforms (menu 1)

The parent types their school's name (or picks it from a list) and sees that school's uniform items
and prices. The shop menu also offers:

- a general price list
- store hours
- "Is my order ready?"
- sizes and availability (answered by AI from the catalogue)
- lay-by information: a 30% deposit secures the items and the balance is due before collection; a
  consultant sets it up

### 3.3 Bulk client: getting a quote (menu 2 or 3)

This is the main flow.

1. **Describe:** the client says what they need, e.g. *"120 maroon school jerseys with the crest,
   sizes 6–16"*.
2. **Clarify:** AI checks whether anything essential is missing (quantity, colour, sizes, branding)
   and asks for it in one message. It asks at most twice, then works with what it has.
3. **Draft quote:** the system builds a quotation (reference `BRQ-Q-YYYYMMDD-NNNN`):
   - **Every item matches the catalogue** (with sensible whole quantities): prices come straight from
     the catalogue, the quote goes out **at once as a PDF** on WhatsApp, and no person is involved.
   - **Anything is unusual** (custom item, odd quantity): the draft goes to the consultants to price.
     The client is told a consultant will send it within about 4 business hours. The AI may suggest
     prices for the consultant, but **the client never sees an unreviewed price**.
4. **The quote** is a PDF showing items, sizes, branding, subtotal, 15% VAT, total and a 30-day
   validity date. The client replies:
   - **accept** to go ahead
   - **changes** to ask for edits (a consultant revises and re-sends)
   - **9** to talk to someone
5. **Expiry:** an unaccepted quote expires automatically after its validity date. If the client
   replies later, they're offered a refresh at today's prices (a consultant re-prices it).

### 3.4 From quote to order

There are three ways an order is created, always starting at **"Awaiting deposit"**:

- **The client accepts on WhatsApp.** The quote is marked accepted and staff create the order.
- **Purchase order:** a manager records the client's PO against a valid quote, which creates the
  order directly.
- **Direct order (menu 4):** for catalogue items, the client lists what they want, sees the items
  and totals, and confirms with "yes". The order is created immediately.

The order (reference `BRQ-O-NNNNN`) takes a **60% deposit / 40% balance** split, calculated to the
cent so the two always add up to the total. Payment details are **never** sent on WhatsApp; a
consultant arranges payment personally.

### 3.5 The order's life

```
Awaiting deposit → (Design proof) → In production → Ready → Completed
```

| Step | What happens | What the client sees |
|---|---|---|
| Deposit recorded | Staff record the payment | "Payment received" receipt with what's still owed |
| Design proof | Staff send a proof link (for branded work) | "Reply **approve** or **changes: …**" |
| Approve / changes | The client replies on WhatsApp, or staff record it | If changes: staff send a new proof |
| In production | Staff start production (deposit and approved proof required) | Stage update and estimated date |
| On hold / delay | Staff pause it (e.g. a supplier fabric delay) | A delay notice |
| Ready | Ready for collection, or dispatched with tracking | "Ready for collection / on its way" |
| Completed | Balance paid, goods collected or delivered | Final update |

At any time the client can type their order reference (or choose menu 5) to see where it is. They
only ever see their own orders.

### 3.6 Problems and complaints (menu 6)

The client picks a category (wrong item, defective, missing item, account query, other) or simply
describes the problem. AI sorts it if needed. They can send photos. A **ticket** is opened (linked to
their order when the bot can find it). The client is told a consultant will respond within about
4 business hours, and the chat goes to a consultant. When staff resolve the ticket, the client is
notified.

### 3.7 Talking to a person (9)

The chat is handed over: the client is told someone will reply, and consultants are emailed.

- **While waiting:** the bot re-assures the client now and then; "0" cancels the request.
- **Once a consultant takes over:** the bot goes completely silent. The conversation is human to
  human until the consultant hands it back or the client types "0".
- Even then, "accept" still works for a quote that's been sent.

---

## 4. The staff journey (dashboard)

### 4.1 Signing in and the home screen

Staff sign in with email and password. Sessions last 8 hours. Removing someone's access, or changing
their role, takes effect immediately.

The **Dashboard** shows KPIs and **work queues**, most urgent first:

1. Client accepted: create the order
2. Needs pricing
3. Quoted: follow up (sent over 3 days ago, or expiring within 5)
4. Awaiting deposit
5. Proof waiting
6. Ready to produce
7. Due soon (within 3 days)
8. Ready: balance owed
9. After-sales (completed with an open ticket)

### 4.2 The Jobs board: one place per customer job

A **job** is a quote plus the order it becomes, plus any tickets. Each job page shows the
conversation, the quote, the order, payments, proofs, tickets and the full history (who did what,
when). It always offers the **next step** as a button. The job's state is worked out from the real
records:

```
Pricing → Quoted → Accepted → Awaiting deposit → Proof → Ready to produce → In production → Ready → Completed
                 ↘ Expired / Declined                                  (After-sales if a ticket is open)
```

Flags highlight problems: **On hold**, **Client waiting**, **Overdue**, **Balance due**, **Unassigned**.

### 4.3 A consultant's typical day

1. **Check email reminders and the queues.** Anything unclaimed for 2 hours (draft quotes, tickets,
   "talk to a person" requests) triggers a reminder email. Chats the consultant took over where the
   client has waited 2 hours also trigger one.
2. **Inbox:** open a chat and either **take it over** (the bot goes silent and the client is told who's
   helping) or **claim** it. Reply in the chat. The composer warns when the client last wrote more than
   24 hours ago (see 5.3). **Hand back** to the bot when done.
3. **Price a quote:** claim the draft, check the items (AI suggestions are marked unconfirmed),
   adjust prices, branding and sizes (it autosaves), then **Price & send**. The PDF goes to the client
   on WhatsApp.
4. **Create the order** once the client accepts.
5. **Record payments:** enter the amount. The system prevents overpaying, refuses a double submit of
   the same form, and records who entered it. "Record deposit + start production now" does both in one
   step.
6. **Send a design proof** and record approval or changes if the client calls instead of replying.
7. **Move the order on:** start production (with an estimated date), mark ready (collection, or
   delivery with tracking), mark collected (the balance can be recorded in the same step).
8. **Upload a size roster** (spreadsheet of names and sizes) for bulk orders and print the **size run
   sheet** for the factory.
9. **Tickets:** claim, work on, and resolve with a note (the client is notified).

### 4.4 What the system won't let you do

These rules are enforced on the server, so no screen, double click or stale browser tab can get around
them:

| Rule | Can a manager override it? |
|---|---|
| An order **on hold** can't move | No. Release the hold first. |
| No production while a **design proof** is out or needs changes | Yes, with a written reason |
| No production before the **deposit** (account-terms clients excepted) | Yes, with a written reason |
| Can't mark **completed** until **paid in full** | Yes, with a written reason |
| A second click on an already-done step is refused ("refresh and try again") | — |
| Payment above what's owed is refused | — |
| Can't revise or decline a quote that has an order | — |

Every override is recorded with the person and the reason, and shows in the job history.

### 4.5 Managers

- **Overrides** for the rules above.
- **Broadcasts:** WhatsApp messages to groups (all clients, clients with active orders, corporate,
  retail). There are also two ready-made notices: a supplier-delay notice to non-retail clients with
  active orders, and a "busy period" notice. Both ask for confirmation, because sent messages can't be
  recalled.
- **Purchase orders:** record a client's PO against a quote, which creates the order.
- **Products and school catalogue:** prices and what each school's uniform consists of. Inactive
  products don't appear in quotes.
- **Analytics:** revenue, top clients, top products.
- **Account terms:** mark trusted clients who don't pay a deposit before production.

### 4.6 Admins

- **Staff:** add people (consultant, manager or admin), change roles, reset passwords, **remove
  access**. Removing access deactivates the account but keeps the person's name on their past work.
- Admins can't remove themselves, and the last admin can't be removed or demoted.
- Staff can change their own password through the API. There's no screen for it yet.

---

## 5. How it works underneath

### 5.1 A WhatsApp message, start to finish

```
Customer's phone → Meta (WhatsApp Cloud API) → our /webhook
  1. Check Meta's signature (forged messages are rejected)
  2. Save the message; ignore it if Meta delivers the same one twice
  3. Reply "OK" to Meta only after it's safely stored (otherwise Meta retries)
  4. Queue it; each customer's messages are handled one at a time, in order
  5. The bot decides the reply; everything the turn changes is saved together
  6. The reply is queued and sent by the worker (retried if WhatsApp is down)
```

### 5.2 The "outbox": nothing gets lost and nothing is sent twice

Every message and email is first written to a **job queue** inside the database, in the same step as
the business change that caused it. A payment and its receipt are saved together or not at all. A
background **worker** picks up queued jobs and sends them:

- **Failures:** retried with growing gaps (up to 8 times), then set aside as "dead" for staff to look at.
- **Hopeless messages** (e.g. an invalid number) are set aside at once, so they don't hold up the
  customer's other messages.
- **Crashes:** if the server crashes or restarts mid-job, the job is picked up again safely. On a
  normal deploy the server finishes what it's doing first.
- **No duplicates:** every step is guarded:
  - the same customer message never creates two quotes, tickets or orders;
  - the same payment form never records two payments;
  - the same broadcast never reaches anyone twice;
  - the same email job never sends twice.
- **Staff take-overs win:** if a consultant takes a chat over while the bot is replying, the
  consultant's change wins and the bot stays quiet.

### 5.3 WhatsApp's 24-hour rule

WhatsApp allows free-form messages only within **24 hours of the customer's last message**. After
that, only **pre-approved templates** may be sent. The system checks this for every message the
business starts (stage updates, receipts, proofs, quote ready, delays):

- Inside 24 h: the normal message goes out.
- Outside 24 h: the matching approved template goes instead.
- **No template configured:** the message is marked "needs template" in the inbox and staff are
  emailed to follow up by phone. **Right now no templates are configured** (see section 8).

### 5.4 Where the AI (Google Gemini) is used, and where it isn't

| AI does | AI never does |
|---|---|
| Understand free-text messages and route them | Decide prices (catalogue prices come from the database) |
| Answer general questions from Braq Uni's information | Approve quotes, payments or production |
| Turn a description into quote lines | Invent products (every line must match the catalogue, or a person prices it) |
| Ask follow-up questions for missing details | Change any order or permission |
| Suggest prices for custom items, marked unconfirmed for staff | Show those suggestions to the customer |
| Sort complaint categories | |

Every AI call has a 20-second time limit and a strict answer format. If the AI is slow, down or
gives a strange answer, the customer is simply passed to a consultant. Nothing breaks.

### 5.5 Automatic background jobs

| Every | Job |
|---|---|
| 30 min | Expire quotes past their validity date |
| 30 min | Email reminders: unclaimed quotes, tickets and chat requests (2 h); consultant chats where the client has waited 2 h |
| 1 min | Recover jobs from crashed workers, settle failed sends, tidy old finished jobs |

### 5.6 Money

- All amounts are in **rand**, calculated in whole cents (no rounding drift).
- Prices exclude VAT. **VAT is 15%**. Totals are always recalculated by the server.
- **Deposit is 60%** of the total and the balance is the rest.
- **Quotes are valid for 30 days.**
- Quote lines are frozen when sent, so a later catalogue price change doesn't alter a sent quote.

### 5.7 Security in brief

- Staff passwords are stored hashed.
- Every dashboard request re-checks that the account is still active.
- Permissions are checked on the server for every action.
- WhatsApp webhooks must carry Meta's signature.
- The database connection is encrypted and, in production, certificate-verified.
- Quote PDFs need a staff login (customers receive theirs as a WhatsApp attachment).
- Logs hide phone numbers, emails and passwords.
- The server refuses to start in production if a key setting is missing or unsafe.

---

## 6. The building blocks

| Part | Technology | Role |
|---|---|---|
| API server | Node.js + Express | Dashboard API, the WhatsApp webhook, the bot |
| Worker | Same codebase (in the API process by default, or separate) | Sends messages and emails, runs scheduled jobs |
| Database | PostgreSQL on Supabase | All data, plus the job queue |
| Dashboard | React (Vite, Ant Design) | The staff web app |
| WhatsApp | Meta Cloud API | Customer channel |
| AI | Google Gemini | Language understanding (see 5.4) |
| Email | Resend | Staff notifications and reminders |

Detail: [ARCHITECTURE.md](ARCHITECTURE.md) · [WHATSAPP_FLOW.md](WHATSAPP_FLOW.md) ·
[BUSINESS_RULES.md](BUSINESS_RULES.md) · [API.md](API.md) · [DATABASE.md](DATABASE.md) ·
[DEPLOYMENT.md](DEPLOYMENT.md)

---

## 7. How sure are we it works?

About **1,450 automated tests** run against a throwaway copy of the database with fake WhatsApp, AI
and email. They never touch real data or message real customers. They cover:

- the bot conversations
- money calculations
- every order rule
- duplicate and crash scenarios
- security and permissions
- the dashboard in a real browser

All pass. The system was audited and hardened on 2026-11-17 (see [AUDIT_REPORT.md](AUDIT_REPORT.md)
and [CHANGELOG.md](CHANGELOG.md)).

**Current status: ready for a controlled staging trial, not yet for live customers.**

---

## 8. ⚠️ What's left before going live

### 8.1 Must do: blocking

| # | What | Why it matters | How |
|---|---|---|---|
| 1 | **Rotate the exposed key** | A value on line 39 of `backend/.env` (no variable name, looks like an API key) was printed into a session log. | Rotate it with its provider and delete the line. |
| 2 | **Update the production database** | Four new safety changes (payment duplicates, bot duplicates, chat reminders, broadcast counts). The new version won't start without them. | `npm run migrate` against production. |
| 3 | **Database certificate** | Production now refuses an unverified database connection. | Download Supabase's CA certificate and set `DB_SSL_CA`. |
| 4 | **Complete the production settings** | The server won't start with a missing or weak secret (webhook secret, 32+ character login secret, verify token, AI and email keys, dashboard address). | Set them, set `NODE_ENV=production`, and start once in staging; it lists anything missing. Set `TRUST_PROXY` if behind a proxy. |
| 5 | **WhatsApp templates** | **Without them, most order updates don't reach customers.** Anything sent more than 24 h after the customer's last message (stage updates, receipts, "quote ready", delays) is held back. | Register the 8 templates in WhatsApp Manager (wording is in the README) and set `WHATSAPP_TEMPLATES`. Meta approval can take a while; start early. |
| 6 | **Check the database's safety rules** | Two uniqueness rules and some data checks are skipped automatically if old data breaks them. | Run a quick check on production (`pg_indexes`, `pg_constraint`); fix any bad rows and re-run the migration. |
| 7 | **Check for demo accounts** | An older demo script could create an admin with a published password if run against production. | Make sure no `thabo@braquni.com`-style demo staff exist in production. |
| 8 | **Load real prices** | Placeholder products are priced at R0 and would be auto-quoted at R0.00. | Check products and school catalogues have real prices. |
| 9 | **Pilot with real customers** | Nothing replaces a real end-to-end run on the live number. | A few friendly clients: quote, accept, deposit, proof, production, collection, plus one complaint. |

### 8.2 Business decisions to confirm

The system currently behaves as follows. Each one is a choice, not a bug, but someone at Braq Uni
should confirm it:

- **Account-terms clients** skip the deposit, but completing their order still needs a manager
  override for "not paid in full".
- **Consultants can record payments.** They're now logged and protected against double entry. Should
  this be managers only?
- **Staff can still turn an accepted quote into an order after it expires.** Customers on WhatsApp
  can't; they get a refresh at today's prices.
- **There's no way to undo or refund a payment** in the dashboard; a mistake needs a database fix.
- A **zero-total order** can never be marked paid. An order **without a known total** is marked fully
  paid by any balance payment.
- The "**4 business hours**" promised to customers is measured in clock hours.
- **Direct WhatsApp orders** don't have the quantity limits auto-quotes have, though the customer
  sees and confirms the items and total first.
- **Lay-by** (30% deposit) is information only; a consultant sets it up by hand.

### 8.3 Known limits: fine for a trial, worth fixing later

| Limit | Effect |
|---|---|
| Broadcasts and "a consultant is now helping you" messages have **no template version** | Customers silent for 24 h+ won't receive them. |
| WhatsApp messages are "at least once" | In a rare crash at exactly the wrong moment, a customer could get one message twice. WhatsApp offers no way to prevent this. |
| Staff login is stored in the browser, and **changing a password doesn't sign out other sessions** | Sessions expire after 8 h, and removing access is instant. |
| **Any staff member can reply to or close any chat** | Take-over, reassign and hand-back respect ownership; plain replies don't. |
| **Failed ("dead") jobs** are visible only to someone with database access | There's no dashboard screen yet; the requeue procedure is in DEPLOYMENT.md. |
| No **password-change screen** | The feature exists in the API, but not in the dashboard yet. |
| Staff email alerts go to **consultants only** | Managers and admins aren't copied. |
| Two ways of calculating an order total can disagree on **old orders** | Run the check in PRODUCTION_READINESS.md against production data. |
| The "quote expiring soon" message exists but **nothing sends it** | Customers aren't nudged before a quote expires. |

---

## 9. Glossary

| Term | Meaning |
|---|---|
| **Job** | One customer request from quote to finished order (plus any complaints) |
| **Quote / quotation** | Priced offer, `BRQ-Q-…`, valid 30 days |
| **Order** | Accepted work, `BRQ-O-…`, with a deposit and balance |
| **Proof** | Design mock-up the client must approve before branded production |
| **Hold** | Order paused (e.g. supplier delay); can't move until released |
| **Override** | Manager skipping a rule, with a recorded reason |
| **Take over / hand back** | Consultant taking a chat from the bot, then returning it |
| **Broadcast** | One message sent to a group of customers |
| **Template** | Meta-approved message format, required after 24 h of customer silence |
| **Outbox / queue / worker** | How messages are stored first and then sent reliably in the background |
| **Account terms** | Trusted clients who don't pay a deposit before production |
| **Dead job** | A message or task that failed every retry and needs a person to look at it |
