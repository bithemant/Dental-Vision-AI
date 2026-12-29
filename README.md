# 🦷 DentalAI

### Dental learning and AI-assisted OPG analysis

DentalAI is being built for both **dental students** and **dentists**. Students can use interactive tools to learn anatomy and practice reading panoramic dental X-rays (OPGs). Dentists can review AI-assisted landmarks and diagnosis findings as part of image review.

**Current development status**

| Module | Status | Purpose |
| --- | --- | --- |
| Landmark detection | Implemented | Identify and display anatomical structures on OPG images. |
| Diagnosis | Implemented | Present AI-assisted findings for dentist review. |
| Forensic age estimation | In progress | Develop age-estimation tools based on dental development indicators. |

The wider platform includes quizzes, drawing practice, image comparison, an interactive tooth chart, and saved case history.

> **Professional review:** AI findings are assistive outputs, not definitive diagnoses. Forensic age estimates are still under development and must not be treated as standalone forensic conclusions. A qualified dental or forensic professional should assess results in context.

## What the platform supports

| Audience / activity | What it provides |
| --- | --- |
| **Dental students** | Explore OPG anatomy, practice landmark identification with quizzes and drawing exercises, and review feedback. |
| **Dentists** | Review detected landmarks and AI-assisted diagnosis findings, with image overlays and case history. |
| **Forensic age estimation** | A module in active development for exploring dental development indicators and age-estimation results. |
| **Image comparison** | Review two radiographs side by side and compare displayed findings. |
| **Tooth anatomy** | Explore an interactive chart of permanent teeth and example health states. |
| **Case review** | Save cases and revisit or export case information. |

## How the workflow works

1. A student or dentist opens a learning or analysis module and selects an OPG image.
2. The web app validates the image and routes it to the analysis method configured for that module.
3. The app displays returned landmarks or findings for study or professional review.
4. The user can continue learning or save the case for later review.

Results depend on the image and configured models. The forensic age-estimation module is currently being developed.

## Accounts and access

Users sign in to access available modules. New accounts may require approval. Moderator and super-admin screens support account review, model selection, and feature access settings.

## Run locally with Docker

### Requirements

- Docker Desktop or Docker Engine with Docker Compose
- A local `.env` file in the project root

### Setup

1. Create a `.env` file in the project root. Set these values:

   - `MYSQL_ROOT_PASSWORD`
   - `MYSQL_PASSWORD`
   - `NEXTAUTH_SECRET` — use a long random value
   - `ML_API_KEY`

   `GEMINI_API_KEY` is optional. Keep `.env` private; it is ignored by Git.

2. Build and start the application:

   ```bash
   docker compose up -d --build
   ```

3. Open [http://localhost:3000](http://localhost:3000).

4. Check the services or view the web app logs:

   ```bash
   docker compose ps
   docker compose logs -f web
   ```

To stop the containers, run:

```bash
docker compose down
```

Docker Compose starts the Next.js web application, Python ML service, and MySQL database. Database migrations run at startup when `RUN_DB_MIGRATIONS=true`.

## Technology

- **Web application:** Next.js and React
- **ML service:** Python and FastAPI
- **Database:** MySQL
- **Local deployment:** Docker Compose

## Application workflow

This diagram separates service startup from the user’s image-analysis, learning, and review flow.

<p align="center">
  <img src="docs/dentalai-workflow.svg" width="100%" alt="DentalAI workflow for students and dentists: Docker starts the web, model, and database services; an OPG upload is routed to an analysis source and returned for learning or dentist review. Landmark detection and diagnosis are implemented; forensic age estimation is in progress." />
</p>
