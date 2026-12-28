# Software Engineering Onboarding Guide

Welcome to the team! As you ramp up on our codebase, we ask everyone to anchor their day-to-day engineering decisions in the core principles below. Rather than treating these as abstract rules, use the examples and checklist as a practical guide for how we write, review, and scale our application.

---

## 1. Pragmatic Engineering Habits

* **DRY (Don't Repeat Yourself):** Every piece of knowledge in our system should have a single, unambiguous, authoritative representation. This goes beyond copy-pasted code—it includes duplicated schemas, documentation, and business rules.
  * *In our app:* If our frontend needs to validate an email format and our backend also validates it, share the validation schema or derive types from a single API contract (e.g., OpenAPI/GraphQL codegen) rather than maintaining two separate regexes that will eventually drift apart.
* **Orthogonality (Decoupling):** Design components so that changing one doesn't ripple unexpectedly into unrelated parts of the system.
  * *In our app:* Your UI component shouldn't know whether data comes from a REST endpoint, a GraphQL query, or a local cache. Put data-fetching behind a clean hook or service layer so swapping the backend doesn't break the component.
* **Tracer Bullets:** When building something new or uncertain, build a thin, end-to-end working slice first (UI -> API -> Database) rather than building every layer completely in isolation.
  * *In our app:* If you're adding a new reporting feature, wire up a barebones button that hits a real endpoint and returns a single hardcoded row from the DB before spending days perfecting the CSS and edge cases.
* **Don't Live with Broken Windows:** Fix small problems—flaky tests, confusing comments, minor warnings—as you spot them so the codebase doesn't signal that low quality is acceptable.
  * *In our app:* If a linter warning or a dead feature flag shows up in a file you're editing, clean it up in a quick follow-up or separate commit rather than letting it rot.

---

## 2. Readable, Maintainable Code

* **Intention-Revealing Names:** Variables, functions, and classes should tell the reader *why* they exist, *what* they do, and *how* they are used without needing a comment to decode them.
  * *In our app:* Prefer `elapsedDaysSinceLastLogin` over `d`, and `getActiveSubscribers()` over `getData()`.
* **Small, Single-Purpose Functions:** Functions should do one thing, do it well, and operate at a single level of abstraction.
  * *In our app:* Instead of a 120-line `processOrder()` function that validates input, charges Stripe, updates the DB, and sends an email, split it into `validateOrder()`, `chargePayment()`, `saveOrder()`, and `sendConfirmationEmail()`.
* **Comments Explain "Why," Not "What":** Clean code should be self-documenting. Reserve comments for explaining business constraints, weird third-party API quirks, or non-obvious trade-offs.
  * *In our app:* Don't write `// increment counter` above `count++`. Do write `// Retry 3x because the legacy shipping API intermittently returns 502 on valid payloads`.
* **Leave Code Cleaner Than You Found It:** Whenever you touch a file, look for small, safe improvements you can make along the way.
  * *In our app:* If you open a file to fix a bug and notice a confusing variable name right next to your change, rename it cleanly before submitting your PR.

---

## 3. Safe, Incremental Refactoring

* **Always Have a Safety Net (Tests First):** Never refactor blindly. Make sure automated tests cover the current behavior before you start rearranging code.
  * *In our app:* If you need to untangle a messy billing calculation, write a few unit tests locking down the current outputs first—then refactor with confidence.
* **Recognize "Code Smells":** Learn to spot warning signs like *Long Methods*, *Duplicate Code*, *Feature Envy* (a function that spends all its time poking at another object's data), and *Primitive Obsession* (using raw strings/ints instead of domain types).
  * *In our app:* Instead of passing `currency: string` and `amount: number` everywhere, bundle them into a `Money` value object so formatting and conversion logic live in one place.
* **Small, Reversible Steps:** Refactor in tiny, atomic steps—running tests after each one—and keep refactoring commits separate from feature/bugfix commits whenever possible.
  * *In our app:* When reviewing your PR, teammates should easily distinguish "I renamed and extracted this helper" from "I changed how user permissions work."

---

## 4. Flexible Architecture & Design Patterns

* **Favor Composition Over Inheritance:** Build flexible systems by combining small, swappable pieces rather than creating deep, brittle class hierarchies.
  * *In our app:* If notifications can be sent via email, SMS, or push, inject a `NotificationChannel` interface into the notifier rather than creating subclasses like `EmailAndSmsUserNotifier`.
* **Program to an Interface, Not an Implementation:** Depend on contracts (interfaces/abstract types) so concrete implementations can change freely.
  * *In our app:* Our file-upload service should depend on a `StorageProvider` interface (`upload()`, `delete()`, `getUrl()`) so switching between local disk in dev and S3 in production requires zero changes to business logic.
* **Use Patterns for Shared Vocabulary (Not Over-Engineering):** Apply established patterns like **Strategy** (swappable algorithms), **Observer** (event-driven updates), or **Factory** (centralized object creation) when they genuinely simplify the code—never just to be clever.
  * *In our app:* If we have five different discount calculations (`PercentageDiscount`, `FlatDiscount`, `TieredDiscount`), the **Strategy Pattern** lets you add a sixth without writing a giant, fragile `switch` statement.

---

## 5. Reliable Data & Distributed Systems

* **Balance Reliability, Scalability, and Maintainability:** Every system decision is a trade-off between fault tolerance (handling failures gracefully), growth (handling load without falling over), and operability (making it easy for engineers to run and debug).
  * *In our app:* Don't just ask "Does this query work on my laptop with 10 rows?" Ask "What happens if this table has 10 million rows or if the externaggl webhook times out?"
* **Choose the Right Data Model & Access Pattern:** Understand how your data is queried before choosing how to store and index it.
  * *In our app:* Add database indexes deliberately based on actual `WHERE` and `JOIN` clauses, and avoid N+1 query loops in API endpoints by batching fetches or using proper joins.
* **Plan for Failure and Consistency Trade-offs:** Networks drop, servers restart, and messages can arrive out of order or twice.
  * *In our app:* Make background jobs and webhook handlers **idempotent**—if a payment confirmation event is delivered twice, your code should recognize the event ID and avoid double-charging or sending two emails.
* **Keep Derived Data Separate from Source-of-Truth Data:** Treat caches, search indexes, and materialized views as rebuildable derivatives of your primary database.
  * *In our app:* If Redis gets wiped tomorrow, our app should be able to recover cleanly by recomputing or refilling cached data from PostgreSQL without permanent data loss.

---

## Pre-PR Checklist

| Focus Area | Quick Gut Check |
| :--- | :--- |
| **Pragmatic & DRY** | Did I duplicate any logic, validation, or config that already exists? |
| **Readability** | Can a teammate read this diff once and immediately understand what it does and why? |
| **Refactoring** | Are my changes backed by tests, and did I leave the surrounding code a little cleaner? |
| **Design Patterns** | Did I decouple my dependencies cleanly without over-engineering a simple problem? |
| **Data & Systems** | Are my queries indexed/batched, and will this fail gracefully or stay idempotent if retried? |