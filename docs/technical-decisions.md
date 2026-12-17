# Technical decisions

These are the main design decisions, with the reasoning and trade-offs. Most were recorded as numbered final decisions in the [API integration contract](api-integration-contract.md) (§0) before implementation started.

| # | Decision | Why | Trade-off |
|---|---|---|---|
| 1 | **Authentication goes from the app directly to Supabase Auth; Express only verifies the token** | Email verification, password hashing and session refresh come built in. Express never sees a password | Each API request asks Supabase to validate the token, which adds latency compared with verifying JWTs locally |
| 2 | **Express forwards the student's own JWT to PostgreSQL; there is no service-role key** | Row-level security applies to every query, so an ownership bug in the API can't leak or change other users' data | The RLS policies have to be correct. A later review found policies to tighten |
| 3 | **All listing reads and writes go through Express** | Validation, ownership rules and the OpenAI key live in one place | The publishable key is in the app, so Supabase's API remains reachable directly. RLS is the real boundary |
| 4 | **Photos upload straight from the phone to a public-read bucket, under `<userId>/<uuid>`** | No large files pass through Express, and Storage policies restrict writes to the user's own folder | Anyone with a photo's URL can view it (documented; a private bucket with signed URLs is the upgrade path) |
| 5 | **The validation rules are plain, tested functions that also serve as the server spec** | Instant feedback in the form, the same rules on the server, and fast unit tests | The rules exist in two codebases. A shared schema package would remove the duplication |
| 6 | **A mock API in the app with the same interface as the real one** | The frontend and its tests progressed before the backend existed, and the UI can be demonstrated offline | The mock can drift from the real API. The contract and tests limit that |
| 7 | **Integer listing IDs in the database, sent as strings in JSON** | Short, readable URLs, while the frontend's `id: string` type stays unchanged | A conversion at the API boundary |
| 8 | **Editing a listing replaces it completely (`PUT`), and responses always include optional fields as `null`** | `JSON.stringify` drops `undefined`, so with partial updates a cleared phone number would silently persist | Clients must send the whole listing |
| 9 | **Search runs only when the user submits it, not on every keystroke** | Fewer API calls, and search history records what students actually meant to look for | No live filtering as you type |
| 10 | **The LLM only expands search keywords; listings always come from the database** | The model can't invent items, and only search text leaves the system | Weaker than semantic (embedding) search. Results depend on keyword overlap |
| 11 | **Recommendations fall back to the original search terms when AI is unavailable** | The feature works without an API key, offline, and in automated tests | Lower quality in fallback mode |
| 12 | **Develop and demo locally first (Expo Go + Express on a laptop + hosted Supabase)** | Fit a course timeline with no hosting cost | The phone and laptop must be on the same network. No public demo |

## Known limitations

TU Marketplace was a course project, demonstrated locally and never deployed for general use. These are the known gaps:

- **Deployment.** The API ran on a laptop on the same Wi-Fi network as the phone. There is no hosted backend or public demo.
- **Platforms.** Tested on iOS with Expo Go. On Android, a photo-upload bug was traced to an unchecked `fetch` response; the fix was not made.
- **Security hardening.** A post-course review found row-level-security policies and an image-URL check that should be tightened before any real deployment.
- **Public photos.** Listing photos are publicly readable by URL (a documented trade-off; see decision 4).
- **Recommendations** use keyword expansion and text matching, not semantic search or a ranking model.
- **Tooling.** There is no CI pipeline, and a few frontend lint warnings remain.

## What I would change next

- Tighten the RLS policies flagged in review, and add the missing Android upload check (`response.ok` plus content validation).
- Add CI to run frontend and backend tests, type checking and linting on every pull request.
- Deploy the API and use a separate demo Supabase project with seed data only.
- Replace keyword expansion with embedding-based search (for example pgvector) once there is enough listing data.
