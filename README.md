# TU Marketplace

TU Marketplace is a mobile marketplace designed for Towson University students to buy and sell items through campus meetups. It was developed by a five-person team for COSC 412 (Software Engineering) at Towson University in Fall 2026.

It was an academic project: built, tested and demonstrated during the course, never deployed for general student use, and never used for real buying or selling. All listings shown were created for development, testing and the course demonstration.

**React Native · Expo · TypeScript · Supabase (PostgreSQL, Auth, Storage) · Node.js/Express · OpenAI API**

<table>
  <tr>
    <td align="center"><img src="screenshots/login.webp" width="180" alt="Log in screen"><br><sub>Towson-only login</sub></td>
    <td align="center"><img src="screenshots/home.webp" width="180" alt="Home feed with available listings"><br><sub>Browse listings</sub></td>
    <td align="center"><img src="screenshots/suggested.webp" width="180" alt="Suggested for You recommendations"><br><sub>AI suggestions</sub></td>
    <td align="center"><img src="screenshots/create-listing.webp" width="180" alt="Create Listing form"><br><sub>Create a listing</sub></td>
  </tr>
</table>

> This repository is my personal case study of the project. The source code is in the team's [original repository](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace).

---

## My role

I developed the mobile frontend and wrote the technical specifications the rest of the team built from.

- **Built:** the React Native/Expo app, including Supabase sign-in, photo upload, and a typed API client with a mock mode, plus **61 automated frontend tests**.
- **Specified:** the **13-endpoint API integration contract**, the **database specification** (schema, row-level security, storage rules) and the **team implementation plan**.
- **Integrated:** I reviewed teammates' branches against those specifications, merged all **8 pull requests** into a working system, and fixed integration issues found during iPhone testing.

The backend API, the AI recommendation service and the Supabase project were built by my teammates (see [Team](#team)).

**Full breakdown with commit and pull-request evidence: [docs/my-contributions.md](docs/my-contributions.md)**

---

## Features

- **Student-only accounts.** Sign-up is limited to `@students.towson.edu` addresses, with email verification.
- **Browse, search and filter** available listings by keyword and category.
- **Listing details:** photos, price, condition, a preferred campus meetup spot, and seller contact.
- **Create listings** with 1–4 photos. The contact email is filled in from the student's account.
- **My Listings:** edit, delete, or mark items as sold.
- **Suggested for You:** recommendations based on recent searches, using an LLM to expand search keywords.

<details>
<summary>More screenshots</summary>
<br>
<table>
  <tr>
    <td align="center"><img src="screenshots/category-filter.webp" width="180" alt="Listings filtered by Electronics"><br><sub>Category filter</sub></td>
    <td align="center"><img src="screenshots/photo-upload.png" width="180" alt="Photo, meetup location and automatic contact email"><br><sub>Photos and contact (email redacted)</sub></td>
    <td align="center"><img src="screenshots/my-listings.webp" width="180" alt="My Listings with sold and available items"><br><sub>My Listings</sub></td>
  </tr>
</table>
<sub>Screenshots are from an iPhone running Expo Go. All listings are development and demo data; most use photos from <a href="https://unsplash.com">Unsplash</a>.</sub>
</details>

---

## Architecture

```mermaid
flowchart LR
  App["Mobile app<br/>React Native · Expo · TypeScript"]
  subgraph Supabase
    Auth["Auth<br/>Towson email + verification"]
    DB[("PostgreSQL<br/>row-level security")]
    Storage["Storage<br/>listing photos"]
  end
  API["REST API<br/>Node.js · Express"]
  LLM["OpenAI API<br/>keyword expansion"]

  App -- "register / log in" --> Auth
  App -- "upload photos (user token)" --> Storage
  App -- "HTTPS + Bearer token" --> API
  API -- "queries run as the user" --> DB
  API -- "recent searches only" --> LLM
```

- Express forwards each student's login token to the database, so **row-level security applies to every query**.
- The OpenAI key stays on the server. The app only holds Supabase's public client key.
- The LLM only expands search terms. Listings always come from the database, and recommendations still work if the AI call fails.

More: [architecture](docs/architecture.md) · [technical decisions](docs/technical-decisions.md)

---

## Testing

| Suite | Result | Written by |
|---|---|---|
| Frontend tests (validation, API client, mock API, auth rules, photo upload) | **61 / 61 passing** | Me |
| Frontend TypeScript check | Passing | — |
| Backend API tests | 54 / 54 passing | Teammates |

The suites were last run on 2026-12-17 with external services disabled. I also tested the app end to end on an iPhone with Expo Go.

---

## AI-assisted development

I used AI coding assistants extensively for drafting documents and generating code. I designed the technical specifications to provide a consistent implementation reference for both my teammates and AI coding assistants, allowing different components to be developed independently. My responsibilities were:

- Setting requirements and writing the specifications and API contract, starting from my initial frontend prototype.
- Making the technical decisions, recorded as a numbered decision log.
- Directing the AI assistants and reviewing the code they generated.
- Coordinating integration across the team's branches.
- Verifying the result with automated tests and on a real iPhone.

---

## Team

| Team member | Role |
|---|---|
| Franklin Bolanos | Mobile frontend, frontend authentication and photo upload; API contract, database specification and implementation plan |
| Joel Kezaala | Database and Supabase project setup |
| Muhammad Abdullah Zia | Express REST API and backend tests |
| Bahram Faisal Rahmani | Search history, AI recommendations and tests |
| Alana Walsh | Test planning, demo and presentation |

Requirements and use cases came from the team's jointly written project report.

---

## Limitations

This was a course project. It was demonstrated locally (the API ran on a laptop), tested on iOS only, and never deployed for general student use. Known issues and next steps are listed in [technical decisions](docs/technical-decisions.md#known-limitations).

---

**Source code:** [COSC-412-Software-Engineering-Project/TU-Marketplace](https://github.com/COSC-412-Software-Engineering-Project/TU-Marketplace) · **Documents I wrote:** [API contract](docs/api-integration-contract.md) · [Database specification](docs/database-specification.md) · [Implementation plan](docs/team-implementation-plan.md)

COSC 412 – Software Engineering · Towson University · Fall 2026
