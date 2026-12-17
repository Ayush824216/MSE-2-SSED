# TaskFlow • Set 2

Standalone implementation based on [the instructor starter](https://github.com/atindeRR/MSE-2-SSED-Evening/tree/5b4e3f8e7015abac16ce91e4d25f9972f2db6ba8). This independent repository is outside the fork network. Image names are prefixed to keep previous releases intact.

## Local build

Copy .env.example to .env and set independent random POSTGRES_PASSWORD and JWT_SECRET values. Keep this file private. Run with Docker Compose v2.

    docker compose up -d --build --wait
    docker compose ps

Open http://localhost:8080 and register. Nginx serves the React build and forwards /api and /health to backend:3000. The backend initializes the schema from its image. PostgreSQL stores data in pgdata. PostgreSQL and Redis have no published ports. Both must be healthy before Node starts.

## Tests

Use a disposable Compose project. The verification script creates test records, recreates PostgreSQL and restarts Redis. Run from Bash with Node, npm, jq and curl available.

    npm ci --prefix tests
    bash scripts/verify.sh
    docker compose down

The API tests run through Nginx. The persistence test writes a task, recreates the database container and checks the same ID. A normal down retains pgdata.

## Publishing

Set repository Actions secrets DOCKERHUB_USERNAME, DOCKERHUB_TOKEN (write access) and POSTGRES_PASSWORD. Use dedicated public Docker Hub repositories mse2-ssed-frontend and mse2-ssed-backend. Push to main or run the workflow manually. The deployment file is tested first with local images and no registry pulls. Missing secrets stop publication after runner tests. Both v1 and latest are refreshed on each successful publish. The workflow verifies registry manifests and tests a fresh deployment on the temporary runner. Only the disposable runner volumes are deleted.

## Image-only deployment

After publishing, copy docker-compose.deploy.yml and a private .env containing both local secrets and DOCKERHUB_USERNAME to a clean directory.

    docker compose -f docker-compose.deploy.yml pull
    docker compose -f docker-compose.deploy.yml up -d --wait
    docker compose -f docker-compose.deploy.yml ps

Use the same database credentials on subsequent starts. The deployment uses latest tags and requires no source tree.
