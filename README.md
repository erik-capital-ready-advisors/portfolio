# Erik Meltzer - Case Studies

I direct AI-built systems for small businesses. I write the specs, set the scope, run QA and hand the work over. AI agents write the code under my direction and review; I do not write it by hand. Below are short write-ups of work I have delivered or built. I leave client names out unless the client has cleared them.

About twelve years in customer-facing technical roles at two software vendors, pre-sales demos a recurring part of both.

Status words used below: **live** (running for a real user), **delivered** (handed over and accepted), **built** (works, tested, not yet in front of a customer), **demo** (works for show only).

---

## 1. Driver-application filing automation for a logistics company

**Status: live, delivered.**

**Problem.** The company's driver applications had stopped reaching its background-check system. Recruiters were re-keying applicants by hand.

**What I did.** I took over a broken automation and got it running again, then extended it. Each application is now filed on its own within minutes, to the right terminal. It skips anyone a recruiter already entered by hand, so the company never pays for the same check twice. If the system stops, the owner gets a push notification on his phone.

**Decisions that were mine.**
- Alerts go by email to a role account, not to the owner's personal address.
- A 30-minute grace window before an alert fires, set from measured run times, not a guess.
- Skip any applicant a recruiter already entered by hand, because each background check costs money.

**What testing caught.** On install day, three defects of one shape turned up: parts that were built, tested and documented, and still broken at the last hop. The alerting script could not read its own settings when launched by the scheduler, so every poll did nothing and the monitor sat down for 48 minutes. The alert recipient's address had never been confirmed, which is why a test email went unanswered. All three were fixed the same day. The test that closed it was a real alert sent end to end on the client's machine; the owner photographed the push notification arriving on his phone.

**Evidence.** 195 automated tests pass at the deployed version. The owner says: "I've hired him for more work since."

---

## 2. Shop Agent Template - an inbox agent for HVAC and plumbing shops

**Status: built (local), fake-mail sandbox running in the cloud. No real mailbox, no customer yet. Pilot targeted for January 2027.**

**Problem.** Small HVAC and plumbing shops run on one shared mailbox. Customers, suppliers, warranty claims and billing notices all land together, and deadlines get missed.

**What it does.** Sorts the shared mailbox into Customers, Suppliers, Warranty, Billing and Junk, plus a "Needs a person" label. It matches backorders to jobs, flags warranty and billing deadlines, drafts routine replies, and sends a 7:30 AM summary.

**Decisions that were mine.**
- **The agent never holds send permission.** It reads mail, creates drafts and applies labels. The shop approves inside its own mailbox and never logs into anything new. On Microsoft 365 the no-send rule is enforced by the mailbox grant; Gmail has no draft-only scope, so there it is enforced by software and tests.
- **One isolated deployment and database per client**, built from one template.
- **Card, bank and SSN numbers are stripped before the model sees an email.** I set the redactor's bar at "nothing worse than the version before it," because every round of review found something new.
- **Rollout in three steps:** baseline, shadow (the agent runs, a person labels a sample by hand), then live.
- **Sequencing:** inbox first, then quotes, then dispatch.

**Evidence.** The repository passes 1,236 automated tests and a no-send proof. The sandbox runs on fake mail only.

---

## 3. Delivery Ledger - tracking agent-built work

**Status: built and shipped to production for my own use; its database is currently paused.**

**Problem.** When AI agents build software across many milestones, it is easy to lose track of which requirement has a test, which defect is open, and what a change request did to the plan.

**What it does.** A web app that holds requirements, test cases, defects, milestones and change requests for a build, and shows what is covered and what is not. Sign-in uses two-factor authentication, and an anonymous visitor sees nothing.

**A defect found along the way.** A second run's QA report would have silently overwritten the first run's defect rows, because both used the same key. Testing caught it before a second run lost any data, and the fix re-keyed the 13 existing rows.

**Evidence.** I checked the production deployment with direct requests, not a dashboard. About 1,550 tests passed at the first release.

---

## 4. Small tools, public code

- **[time-tracker](https://github.com/erik-capital-ready-advisors/time-tracker)** - a local-first attention tracker: a Node engine, a Chrome extension and a React dashboard. Built to show where a person running several businesses actually spends their time. Built, tested, public.
- **[dev-fest-session-scheduler](https://github.com/erik-capital-ready-advisors/dev-fest-session-scheduler)** - "Backtime," a run-of-show timing tool where the arithmetic is verified in the terminal before any interface exists. Has a one-file offline version for venues with locked-down networks.

---

*[GitHub](https://github.com/erik-capital-ready-advisors) | [LinkedIn](https://www.linkedin.com/in/erikmeltzer)*
