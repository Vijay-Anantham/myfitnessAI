# fitnessGuideAI

## Project overview
fitnessGuideAI is an AI-driven assistant to generate personalized fitness and nutrition guidance. The project aims to combine user profiles, a curated exercise/nutrition knowledge base, and lightweight ML models to provide tailored plans, progress tracking, and basic insights while prioritizing privacy and reproducibility.

## General project guidelines
- Keep the repository modular: /backend, /frontend, /models, /data, /docs, /tests.
- Prefer readable, well-documented code and small commits. Follow a chosen style guide (PEP8 / ESLint).
- Write automated tests for core logic and APIs. Run tests in CI on every PR.
- Containerize services with Docker and provide docker-compose for local dev.
- Track data provenance: store dataset metadata, licensing, and preprocessing steps under /data.
- Protect user data: minimal storage, encryption at rest/in transit, and clear privacy docs.
- Use semantic versioning and maintain a changelog.
- Keep models and training reproducible: record hyperparameters, seeds, and environment (requirements.txt or environment.yml).

## Phase 1 — MVP plan
Goals: deliver a working end-to-end MVP that demonstrates personalized recommendations and basic UI.

1. Define MVP scope (1 week)
    - Required features: user signup/login, user profile (goals, constraints), exercise & nutrition library, simple recommendation engine, REST API, minimal web UI.
    - Acceptance criteria for each feature.

2. Data & schema (1 week)
    - Curate small core dataset for exercises and nutrition entries.
    - Define DB schema and seed data scripts.

3. Backend & API (1–2 weeks)
    - Implement auth (JWT), core REST endpoints for profiles, plans, and content.
    - Integrate simple rule-based recommender; expose an endpoint for recommendations.

4. Model prototype (1–2 weeks, parallel)
    - Build a lightweight prototype (heuristic or small ML model) for personalization.
    - Log inputs/outputs for iteration.

5. Frontend skeleton (1 week)
    - Minimal UI to register, view profile, request and display a plan.

6. Testing & CI (ongoing)
    - Unit tests for backend logic, basic integration tests for API.
    - CI pipeline with linting, tests, and build.

7. Deployment & docs (1 week)
    - Dockerize services, add a staging compose, write setup and run instructions in README and /docs.

Estimated total: 4–6 weeks depending on team size and scope adjustments.

## Next files to add
- plan.md (detailed roadmap)
- architecture.md (components and data flow)
- CONTRIBUTING.md
- data/README.md (dataset details and licenses)

Private info or PHI should not be stored in the repo. Begin Phase 1 by committing schema, seed data, and the backend API skeleton.