# 🦷 DentalAI

### A hands-on learning platform for dental students

DentalAI was made to help dental students study panoramic dental X-rays (OPGs) through interactive practice. Students can explore labeled anatomy, practice identifying structures, test their understanding, and review how AI-assisted tools display possible findings.

The project brings these activities together in one place: image exploration, quizzes, drawing exercises, tooth-chart study, and case comparison. Its purpose is education and practice, not making clinical decisions.

> **For educational use:** AI-generated findings, age estimates, and reports are learning aids. They are not a diagnosis and do not replace assessment by a qualified dental professional.

## What students can learn and practice

| Learning area | What the application provides |
| --- | --- |
| **Explore OPG anatomy** | View detected structures with labels, colored outlines, and adjustable overlays. |
| **Practice landmark identification** | Take quizzes based on detected landmarks, with visual prompts and feedback. |
| **Practice drawing** | Trace anatomical structures on an image and review feedback based on position and shape. |
| **Study dental findings** | Explore example pathology findings and how they are grouped and displayed. |
| **Learn forensic concepts** | Review dental development indicators used in educational age-estimation exercises. |
| **Compare images** | Place two radiographs side by side and review differences in the displayed findings. |
| **Study tooth anatomy** | Explore an interactive chart of the permanent teeth and example health states. |
| **Review learning cases** | Browse saved cases and export reports or case information. |

## How the learning workflow works

1. Open a panoramic image in one of the learning modules.
2. Explore the labels or overlays produced by the configured analysis tools.
3. Practice with a quiz, drawing activity, or comparison view.
4. Review the feedback and revisit the anatomy or case details.

The exact results depend on the image and the configured models. Treat them as examples to discuss and verify during learning.

## Accounts and access

Students can use the learning modules after signing in. New accounts may need approval before access is enabled. Moderator and super-admin screens support account review, model selection, and feature access settings.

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

The Docker setup starts MySQL, the Python ML service, and the Next.js web application. Database migrations run at startup when `RUN_DB_MIGRATIONS=true`.

## Technology

- **Web application:** Next.js and React
- **ML service:** Python
- **Database:** MySQL
- **Local deployment:** Docker Compose

## Project goal

DentalAI is a student learning project that makes dental-image concepts easier to explore through hands-on software. It is intended to support study, practice, and discussion in a learning environment. It is not designed to replace a dentist’s examination or professional judgment.

---

## Application workflow

Follow the flow from left to right: Docker starts the services, a student submits an OPG image, and the app returns an interactive learning view.

```mermaid
flowchart LR
    subgraph START["🚀 Start the stack"]
        direction TB
        Compose["Docker Compose<br/>build and start"] --> Web["Next.js + React<br/>web app"]
        Compose --> ML["Python FastAPI<br/>YOLO models"]
        Compose --> DB[("MySQL<br/>database")]
    end

    subgraph LEARN["🦷 Student learning flow"]
        direction LR
        Student(["Dental student"]) --> Module["Choose a module<br/>Upload an OPG"]
        Module --> API["Next.js API<br/>Validate and route"]
        API --> Choice{"Analysis source"}
        Choice -->|Custom model| ML
        Choice -->|Gemini| Gemini["Google Gemini API"]
        Choice -->|Demo or fallback| Mock["Mock analysis"]
        ML --> Results["Landmarks<br/>or findings"]
        Gemini --> Results
        Mock --> Results
        Results --> Practice["Interactive study<br/>Overlays · quiz · drawing · compare"]
        Practice --> Save{"Save this case?"}
        Save -->|Yes| Records["Records API<br/>Prisma"]
        Records --> DB
        Save -->|No| Continue(["Keep learning"])
    end

    classDef start fill:#172554,stroke:#60a5fa,color:#eff6ff,stroke-width:2px;
    classDef student fill:#064e3b,stroke:#34d399,color:#ecfdf5,stroke-width:2px;
    classDef route fill:#1e3a8a,stroke:#93c5fd,color:#eff6ff,stroke-width:2px;
    classDef model fill:#4c1d95,stroke:#c4b5fd,color:#faf5ff,stroke-width:2px;
    classDef result fill:#134e4a,stroke:#5eead4,color:#f0fdfa,stroke-width:2px;
    classDef store fill:#7c2d12,stroke:#fdba74,color:#fff7ed,stroke-width:2px;

    class Compose,Web start;
    class Student,Module,Practice,Continue student;
    class API,Choice route;
    class ML,Gemini,Mock model;
    class Results result;
    class DB,Records,Save store;
```
