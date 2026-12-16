# Erik Meltzer - Case Studies

I direct AI-built systems for small businesses. I write the specs, set the scope, run QA and hand the work over. AI agents write the code under my direction and review. Below are short write-ups of work I have delivered or built. I’ve excluded client names due to NDA requirements.

I’ve spent about twelve years in customer-facing technical roles at two enterprise software vendors, where I did pre-sales demos, installation, end user training, launch and technical support and debugging.

---

## How I run a build

![The five steps of a build: intake, approval, build, verify, handover](diagrams/build-method-animated.svg)

1. **Intake.** I turn the client's raw material (recordings, existing prompts, written briefs, a prototype) into a written spec the client can read and approve. The spec lists every outside service the build touches.
2. **Approval.** The client approves the spec and the design before any build starts. I declare the security posture in the spec instead of leaving it for the agents to invent.
3. **Build.** Work goes in priced milestones, one at a time. Any scope change becomes a written change request that amends the spec.
4. **Verify.** I write the acceptance criteria and a test for each. Then I check by hand what no agent can reach, such as anything behind a sign-in.
5. **Handover.** The client receives the repository and an end-user guide. Client-facing documents live in the client's own shared folder and the code lives in the repository, one copy of each, so nothing drifts.

---

## 1. Driver-application filing automation for a logistics company

**Status: live, delivered.**

![How an application is filed, and how a stall raises an alert](diagrams/filing.svg)

**Problem.** The company's driver applications had stopped reaching its background-check system. Recruiters were re-keying applicants by hand.

**What I did.** I took over a broken automation and got it running again, then extended it. Each application is now filed on its own within minutes, to the right terminal. It skips anyone a recruiter already entered by hand, so the company never pays for the same check twice. If the system stops, the owner gets a push notification on his phone.

**Decisions that were mine.**
- Alerts go by email to a role account, not to the owner's personal address.
- A 30-minute grace window before an alert fires, set from measured run times, not a guess.
- Skip any applicant a recruiter already entered by hand, because each background check costs money.

**What testing caught.** On install day, three defects of one shape turned up: parts that were built, tested and documented, and still broken at the last hop. The alerting script could not read its own settings when launched by the scheduler, so every poll did nothing and the monitor sat down for 48 minutes. The alert recipient's address had never been confirmed, which is why a test email went unanswered. All three were fixed the same day. The test that closed it was a real alert sent end to end on the client's machine; the owner photographed the push notification arriving on his phone.

**Evidence.** 195 automated tests pass at the deployed version. The owner says: "I've hired him for more work since."

---

## 2. A marketing website with a publishing area, for a cybersecurity firm

**Status: delivered and live.**

![How a website build runs: discovery, structure, copy, client approval, build, QA and launch](diagrams/website-build.svg)

**What I did.** I ran the build through my 20-step website process, from intake to launch. The client's brand, audience and competitors came first, then the site structure and design system, then every page's copy in a document the client read and approved before any build started. AI agents built the components and pages from those approved specs under my direction, and ran automated fix loops. I reviewed the result and walked the client through it before launch. The client now publishes new posts on their own from a private area of the site.

---

## 3. A platform for a client

**Status: in progress. One milestone delivered and accepted; three more are with the client for review (as of 2026-12-16). Not yet launched.**

**My role.** I turned the client's brief into a written spec and a priced milestone plan, each milestone with its own acceptance criteria and review window. AI agents write the code under my direction; I do not write it by hand. I run QA: a test-case workbook tied to the acceptance criteria, plus hand checks on what no agent can reach, such as anything behind a sign-in and the data on the live site. Scope changes go through numbered written change requests that amend the spec. The code lives in the client's own repository, and the client receives an end-user guide at handover.

---

## 4. A script-writing platform for a content founder

**Status: delivered and in use by the client.**

**Problem.** A founder who posts short videos every day needed scripts that sounded like him. The tools he had tried produced scripts he hated.

**What I did.** I took over an existing codebase and directed the work for 22 days: 100 of the repository's 144 commits, under my direction, with AI agents writing the code. The platform scrapes competitor reels, ranks them against each account's own normal performance, matches hooks by meaning from a 405-hook library, and drafts scripts in the founder's voice. He rates every batch himself, and nothing ships to production on a model judge's say-so.

**Decisions that were mine.**
- **The client's ratings are the quality gate, not a model's score.** An automated judge proved too noisy, with swings of one to two points per batch, so a change to the script writer ships only after the founder rates a batch at 4.0 or better.
- **Rank each reel against its own account.** A small account's breakout should not be buried under a big account's average post.
- **Check the scorer against his taste.** An audit found the automated hook scorer ranked hooks the opposite way from the founder's own ratings. I had it re-tuned against 25 hooks he had rated himself, so its scores now follow his taste.

**Evidence.** His average rating of new drafts moved from about 2.5 to 4.0 out of 5. The test suite grew from 93 to 191 tests. The client has hired me four more times since.

---

## 5. Shop Agent Template - an inbox agent for HVAC and plumbing shops

**Status: built (local), fake-mail sandbox running in the cloud. No real mailbox, no customer yet. Pilot targeted for January 2027.**

![What the inbox agent can and cannot do with a shop's mailbox](diagrams/inbox-agent.svg)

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

## 6. Delivery Ledger - tracking agent-built work

**Status: built and shipped to production for my own use; its database is currently paused.**

![What the Delivery Ledger tracks and what it shows](diagrams/ledger.svg)

**Problem.** When AI agents build software across many milestones, it is easy to lose track of which requirement has a test, which defect is open, and what a change request did to the plan.

**What it does.** A web app that holds requirements, test cases, defects, milestones and change requests for a build, and shows what is covered and what is not. Sign-in uses two-factor authentication, and an anonymous visitor sees nothing.

**A defect found along the way.** A second run's QA report would have silently overwritten the first run's defect rows, because both used the same key. Testing caught it before a second run lost any data, and the fix re-keyed the 13 existing rows.

**Evidence.** I checked the production deployment with direct requests, not a dashboard. About 1,550 tests passed at the first release.

---

## 7. The agent fleet behind the work

My recent builds, including Shop Agent Template and Delivery Ledger, come from a fleet of AI agents that I run. The code stays private because it is the tool I deliver with. Here is what it does and what it has caught.

![How the agent fleet builds from an approved spec, is reviewed by independent checks, and gets a human check](diagrams/fleet.svg)

**What it does.** It takes a spec the client has approved and builds it in small batches. Independent reviewers who did not write the code then check the result. One boots the application and sends real requests to every screen and endpoint. One checks each security boundary. One checks the build against the spec.

**What it has caught on real builds.**
- An application whose test suite was green while its primary endpoint failed on every real request.
- Two-factor sign-in that the web app enforced and that anyone could skip by calling the database directly.
- Screens behind a sign-in that no agent could reach, so the tests never touched them and stayed green.

**Its limits, which I plan around.** Passing tests are not proof: the first and third findings above survived a green test suite. Anything behind a sign-in gets a human check before I call a milestone done. The fleet has never run its own deployment step, so I check deployment myself.

---

## 8. Small tools, public code

- **[time-tracker](https://github.com/erik-capital-ready-advisors/time-tracker)** - a local-first attention tracker: a Node engine, a Chrome extension and a React dashboard. Built to show where a person running several businesses actually spends their time. Built, tested, public.
- **[dev-fest-session-scheduler](https://github.com/erik-capital-ready-advisors/dev-fest-session-scheduler)** - "Backtime," a run-of-show timing tool where the arithmetic is verified in the terminal before any interface exists. Has a one-file offline version for venues with locked-down networks.

---

*[GitHub](https://github.com/erik-capital-ready-advisors) | [LinkedIn](https://www.linkedin.com/in/erikmeltzer)*
