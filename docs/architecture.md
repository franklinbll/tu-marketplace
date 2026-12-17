# Architecture

TU Marketplace has three parts: a React Native mobile app, a Node.js/Express REST API, and Supabase, which provides PostgreSQL, authentication and file storage. An external LLM (the OpenAI API) is used for one narrow task: expanding search terms.

Source code: [original repository](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace), in `frontend/`, `backend/` and `database/`.

## Components

```mermaid
flowchart TB
  subgraph Phone["iPhone · Expo Go"]
    UI["Screens<br/>feed · details · create/edit · my listings · profile"]
    AuthP["AuthProvider<br/>session state, Towson-domain gate"]
    Client["API client<br/>typed requests, timeouts, error mapping"]
    Mock["Mock API<br/>(offline development)"]
    Upload["Photo upload<br/>validation · per-user paths · cleanup"]
  end
  subgraph Backend["Express API (Node.js)"]
    MW["requireAuth<br/>verifies the JWT, requires a confirmed email"]
    Routes["Routes: listings · me · lookups ·<br/>search-history · recommendations"]
    Svc["Services: validation · listings ·<br/>recommendations · AI"]
  end
  subgraph SB["Supabase"]
    SAuth["Auth"]
    PG[("PostgreSQL<br/>6 tables · listing_details view · RLS")]
    Bucket["Storage bucket<br/>listing-images"]
  end
  OpenAI["OpenAI Responses API"]

  UI --> AuthP --> SAuth
  UI --> Client
  Client -. "mock mode" .-> Mock
  Client -- "Bearer JWT" --> MW --> Routes --> Svc
  UI --> Upload --> Bucket
  Svc -- "user's JWT (RLS applies)" --> PG
  Svc -- "query strings only" --> OpenAI
```

| Layer | Responsibility | Built by |
|---|---|---|
| Mobile app (`frontend/`) | UI, client-side validation, auth session, photo upload, API calls | Franklin Bolanos |
| REST API (`backend/`) | Token check, validation, ownership rules, listing CRUD, search history | Muhammad Abdullah Zia |
| Recommendations (`backend/src/services/ai*`, `recommendation*`) | Search history → keyword expansion → matching listings | R4 owner (Bahram Faisal Rahmani, per the team plan) |
| Database (`database/`) | Schema, RLS, storage policies, seed data | SQL written in the [database specification](database-specification.md) by Franklin; committed and deployed to Supabase by Joel Kezaala |
| Contracts (`docs/`) | API contract, database spec, implementation plan | Franklin Bolanos |

## Sign-in and authenticated requests

```mermaid
sequenceDiagram
  participant A as App
  participant S as Supabase Auth
  participant E as Express
  participant D as PostgreSQL (RLS)
  A->>A: Check the email ends in @students.towson.edu and the password is 8–72 chars
  A->>S: signUp / signInWithPassword
  S-->>A: Session (access + refresh token) once the email is verified
  A->>E: GET /api/v1/listings (Authorization: Bearer JWT)
  E->>S: getUser(JWT)
  S-->>E: User (must have a confirmed email)
  E->>D: Query listing_details as that user
  D-->>E: Rows allowed by RLS
  E-->>A: JSON (standard shape, string IDs)
```

The Towson-domain rule is enforced in three places: the app, the `profiles` table's CHECK constraint, and the trigger that creates a profile for each new auth user.

## Creating a listing with photos

```mermaid
sequenceDiagram
  participant A as App
  participant B as Storage (listing-images)
  participant E as Express
  participant D as PostgreSQL
  A->>A: Validate form + 1–4 photos (type, ≤ 5 MB)
  par each photo
    A->>B: upload userId/uuid.ext with the user token
  end
  alt every upload succeeded
    A->>E: POST /listings with the public image URLs
    E->>E: Validate fields and check each image is in the caller folder
    E->>D: insert listing + replace_listing_images RPC
    E-->>A: 201 Listing
  else an upload or the save failed
    A->>B: remove the files uploaded in this attempt (best effort)
    A-->>A: Show the error, nothing is half-created
  end
```

## Recommendations ("Suggested for You")

1. When a student **submits** a search (2+ characters), the app records it with `POST /search-history`.
2. `GET /recommendations` reads that student's recent searches (RLS limits each student to their own history).
3. Express sends **only the query strings** (no user ID, email or listing data) to the OpenAI Responses API, with a strict JSON schema. The model returns up to 15 related keywords.
4. Express matches those keywords against **Available** listings, excludes the student's own listings, ranks the matches and returns up to 20.
5. If there is no API key, or the call fails or times out, Express uses the original search terms instead (`state: "fallback"`). The feature still works without AI.

## Security model

- **Row-level security on every table.** No policies are granted to anonymous users. Students can read only available listings or their own. Only the owner can change or delete a listing, and a trigger blocks changing a listing's seller or ID and moving it back from Sold to Available.
- **No service-role key** in the app or the API. Express acts with the caller's own token.
- **Storage:** 5 MB limit, image types only, and uploads and deletes restricted to the caller's own folder. Photos are public-read by design, which was a documented trade-off.
- **Secrets:** `.env` files are git-ignored. The OpenAI key exists only on the backend.
- **Known gaps:** a post-course review identified RLS policies to tighten before any real deployment (see [Known limitations](technical-decisions.md#known-limitations)).

## Data model (summary)

`profiles` (one per verified user) · `categories` · `meetup_locations` · `listings` (integer identity IDs, exposed as strings) · `listing_images` (ordered, 1–4 per listing) · `search_history` (private per user) · view `listing_details` (`security_invoker`, an API-shaped read model). Full DDL and policies: [database-specification.md](database-specification.md).
