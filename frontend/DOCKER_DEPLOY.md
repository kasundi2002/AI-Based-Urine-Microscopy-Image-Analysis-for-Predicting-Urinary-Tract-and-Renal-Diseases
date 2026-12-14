# Docker Hub Deployment

## Build and Push From Your Local Machine

Create a `.env` file inside `frontend/`:

```env
DOCKERHUB_USERNAME=your-dockerhub-username
IMAGE_TAG=latest
VITE_BACKEND_URL=http://your-backend-ip-or-domain:5000
```

Log in to Docker Hub:

```bash
docker login
```

Build the image:

```bash
docker compose -f docker-compose.build.yml --env-file .env build
```

Push it to Docker Hub:

```bash
docker compose -f docker-compose.build.yml --env-file .env push
```

## Pull and Run on the Ubuntu VPS

Copy `docker-compose.yml` and `.env` to the VPS, then run:

```bash
docker compose --env-file .env pull
docker compose --env-file .env up -d
```

The frontend will run on port `80`.

## Rebuild After Backend URL Changes

Vite reads `VITE_BACKEND_URL` during the image build. If the backend URL changes, update `.env`, rebuild, push again, then pull the new image on the VPS.
