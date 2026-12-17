# My contributions

**Franklin Bolanos** · TU Marketplace · COSC 412, Towson University, Fall 2026 · five-person team

My assigned role was frontend and frontend authentication (role R1 in the team plan). This page separates the work I **implemented**, the work I **specified** that teammates implemented, the work I **coordinated**, and the work my **teammates** did. Commit and pull-request links point to the [original repository](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace).

Numbers come from `git log`/`git blame` of the original repository's `main` branch and a local test run on 2026-12-17.

## At a glance

| | |
|---|---|
| Frontend source I wrote | ~2,800 lines of TypeScript/TSX (all of `frontend/src`) |
| Frontend tests I wrote | 61 tests in 5 suites, all passing |
| Specifications I wrote | API contract (13 endpoints), database specification, team implementation plan |
| Pull requests | Merged all 8 (#29–#36), including 3 teammates' branches |

I built this work with substantial help from AI coding assistants, which I directed and whose output I reviewed and tested. See [AI-assisted development](../README.md#ai-assisted-development).

---

## 1. Implemented

| Work | What it involved | Evidence |
|---|---|---|
| **Mobile frontend** | Expo/React Native app with a listing feed, search, category filter, details with photo gallery, create/edit form with validation, and My Listings (mark sold, delete with confirmation). I also cleaned out the Expo starter template | [`051d274`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/051d274ffd34eecc7df3340e97394a1f84a7fa0a), [`1790865`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/179086589ebc97a55f0a7842ff2bc45648c84c78) |
| **Domain model and validation** | Listing types, enumerations and form rules written as plain, tested functions. The same rules became the server's validation contract | `frontend/src/listings/model.ts`, 9 tests |
| **Typed API layer and mock API** | HTTP client with timeouts, parsing of the contract's error format into a typed `ApiError`, DTO mappers, and a full in-memory mock of the API so frontend work could continue before the backend existed | [`c8585e8`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/c8585e8558a6d2fabab9077bf0bdfd430e96cdca), 27 tests |
| **Frontend authentication** | Supabase register, log in and log out; email-verification gate; `@students.towson.edu` rule; password limits (8–72 characters, matching bcrypt's limit); persistent sessions; passing the access token to the API client | [`3caa70b`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/3caa70bc298b6aa0a2386766cace33da7e126a10), 10 tests |
| **Photo upload** | Upload 1–4 photos directly to Supabase Storage under `<userId>/<uuid>`, with type and size checks and best-effort cleanup when a save fails. The listing's contact email is filled in automatically from the account | [`982f079`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/982f079f4894128847e3d3398876657a7b8eea03), 15 tests |
| **One backend change** | Rewrote the LLM prompt for keyword expansion after testing recommendations on the device | [`1324c5f`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/1324c5fd96a4212953d5e292caadcec7025ad3a7) |
| **Repository hygiene** | Git-ignored all `.env*` files across the repository before anyone added secrets | [`2713441`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/271344115bf2f76931f89eb69bc121231cc81389) |
| **Documentation and demo prep** | Project README with setup steps for Windows and macOS, troubleshooting, and screenshots. I tested a fresh clone and fixed the problems it exposed. I also wrote a local script that created realistic demo listings through the real API for the presentation | [`37bef48`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/37bef48740fffd9feee4d5d1d540e11b7492482d), [`5131b14`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/5131b14ed43c6f453ebb23db5e27a367802ee832), [`ac99df1`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/ac99df11de69933871ee16c458706518155ae1bf) |

## 2. Specified (teammates implemented)

| Document | What it defined | How it was used |
|---|---|---|
| [API integration contract](api-integration-contract.md) | 13 endpoints (0–12), the standard error format, the listing data model and enumerations, server validation rules, the photo-upload workflow, the recommendation algorithm, environment variables, and a change process | The Express API implements these endpoints, error codes and response shapes |
| [Database specification](database-specification.md) | 6 tables, an API-shaped view, triggers, row-level security, storage policies, seed data, RLS test queries, and requirement traceability. It refines the database design from the team's Sprint 2 report | The SQL committed to `database/` matches the SQL in this document line for line. Joel Kezaala committed it and configured the Supabase project |
| [Team implementation plan](team-implementation-plan.md) | Role definitions (R1–R5), branch layout, PR review rule, milestones, per-role task lists, hand-offs, and Git safety rules | Used as the team's working plan. Teammates chose their own roles |

Evidence: [`72a0abc`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/72a0abc6ddbf0384272e9820f15af10a6c83ec00) (first versions) and [`d07a920`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/d07a9203313bfbddf40e8d3120f829fbbf7a8dd2) (final baseline), both 2026-11-16. The spec-derived SQL was committed in [`da9eb93`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/da9eb93b65cb88ed53665342697124ecd02fb530) and merged in [PR #30](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/pull/30).

These documents were written so a teammate, or a teammate's AI coding assistant, could implement a part without waiting for a meeting. Each rule is tagged with its source (a requirement ID, existing code with file and line, or a numbered final decision), and open technical assumptions are marked for verification.

## 3. Coordinated

- **Final decision baseline.** I collected open questions (auth model, photo limits, AI provider, ID format, public vs. private photos) and recorded the team's final answers in one numbered list (contract §0).
- **Integration.** I reviewed teammates' branches against the specifications before merging, then merged all eight pull requests on 2026-11-25 and 2026-11-26: [#29](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/pull/29) frontend, [#30](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/pull/30) database, [#31](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/pull/31) Express API, [#32](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/pull/32) AI recommendations, [#33](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/pull/33) auth, [#34](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/pull/34) photo uploads, [#35](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/pull/35)–[#36](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/pull/36) docs.
- **Process fixes.** After a branch switch partially deleted frontend files, I found the cause and added Git safety rules to the plan (§2.1).

I didn't hold a formal lead or manager title. Earlier in the semester, project coordination and architecture were assigned to other teammates.

## 4. Cross-stack troubleshooting (examples)

- **"Session expired" right after a successful login.** I traced it through the app's token handling and the API's auth middleware to an unreachable Supabase URL in the backend configuration. The middleware reported "session expired" for what was really a network failure. Fixed in configuration.
- **14-byte photos on Android.** I traced it to the app not checking a `fetch` response: Expo's Android runtime returns a small "File not found" body for a missing local file. Root cause confirmed; the fix is still open (the app was tested on iPhone).
- **Fresh-clone setup on Windows.** A PowerShell execution-policy error during install led to corrected setup instructions.

## Evidence index

The main commits and pull requests behind this page, all in the [original repository](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace):

| Contribution | Commit | Pull request |
|---|---|---|
| Frontend prototype (feed, search, filters, details, create/edit with validation, My Listings) | [`1790865`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/179086589ebc97a55f0a7842ff2bc45648c84c78) | merged via [#29](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/pull/29) |
| Typed API client, error mapping, mock API, 27 tests | [`c8585e8`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/c8585e8558a6d2fabab9077bf0bdfd430e96cdca) | [#29](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/pull/29) |
| Supabase authentication | [`3caa70b`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/3caa70bc298b6aa0a2386766cace33da7e126a10) | [#33](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/pull/33) |
| Photo upload and automatic contact email | [`982f079`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/982f079f4894128847e3d3398876657a7b8eea03) | [#34](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/pull/34) |
| API contract, database specification, implementation plan | [`72a0abc`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/72a0abc6ddbf0384272e9820f15af10a6c83ec00), [`d07a920`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/d07a9203313bfbddf40e8d3120f829fbbf7a8dd2) | — |
| LLM keyword-expansion prompt | [`1324c5f`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/1324c5fd96a4212953d5e292caadcec7025ad3a7) | — |
| README, setup guide, screenshots | [`37bef48`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/37bef48740fffd9feee4d5d1d540e11b7492482d), [`5131b14`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/5131b14ed43c6f453ebb23db5e27a367802ee832), [`ac99df1`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/ac99df11de69933871ee16c458706518155ae1bf) | [#35](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/pull/35), [#36](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/pull/36) |
| Integration of teammates' work | — | [#30](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/pull/30) database, [#31](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/pull/31) Express API, [#32](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/pull/32) AI recommendations |
| Browse all frontend code | [`frontend/src`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/tree/main/frontend/src) · [`frontend/tests`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/tree/main/frontend/tests) | |

## 5. Implemented by teammates

| Teammate | Work |
|---|---|
| Muhammad Abdullah Zia | Created the repository. Built the Express backend structure, auth middleware, listing endpoints 0–10, validation, data access, 34 tests, a Postman collection and the backend README ([`bfe0b0b`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/bfe0b0b563641790912191a41b23b2eab92490e7)) |
| Bahram Faisal Rahmani (R4, per the team plan) | Search history, recommendation service, OpenAI integration, 20 tests ([`2e47f46`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/2e47f46423a61ee577ef134a0506797f281ca0d3)) |
| Joel Kezaala | Supabase project setup and configuration; committed the database SQL ([`da9eb93`](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace/commit/da9eb93b65cb88ed53665342697124ecd02fb530)) |
| Alana Walsh | R5 role in the plan (test planning, demo, presentation); her work is outside the repository |

The requirements and use cases (REQ-01–REQ-12, UC-01–UC-12) came from the team's jointly written project report.
