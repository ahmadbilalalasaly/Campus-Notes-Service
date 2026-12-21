# Architecture & Containerization Notes

- Base Image: node:20-alpine is used for a lightweight and fast container footprint.
- Port: The web service listens on port 3000 inside the container and maps to port 3000 on the host.
- Healthcheck: Built-in check probes /health every 30 seconds to verify container stability.
## VPS Deployment Notes (Assignment #3)
- **Environment:** iximiuz Labs VM (`notes-vm`), Ubuntu 24.04.5 LTS, Docker (`docker.io`).
- **Build & Run:** Built `campus-notes:latest` from `Dockerfile` and ran `notes-app` on port `3000:3000`.
- **Verification:** Confirmed container `Up` via `docker ps` and `/health` returning `HTTP/1.1 200 OK` (`{"status":"UP","service":"Campus-Notes-Service"}`).
- **Challenges & Fixes:** Experienced input lag/character repetition in the browser Web Console; resolved by entering short commands once the prompt stabilized. No public IP was exposed by the lab UI, so verification was performed locally on port `3000`.
