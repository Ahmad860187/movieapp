# Video store: Django CRUD app with Docker, Jenkins and Kubernetes

A small Django app for keeping a list of movies (title, two actors, director, genre, release year) with
create, view, edit and delete pages. It was the app for a series of AUB lab exercises in fall 2025 on how to
containerize with Docker, run as several containers with Docker Compose, and build and deploy to Minikube
from a Jenkins pipeline.

## The app

- `videos/models.py`: one `Video` model. `release_year` is validated between 1888 and 2100 and the genre is
  a fixed choice list.
- `videos/views.py` and `videos/urls.py`: function-based list, detail, create, update and delete views.
  The list is sorted by title.
- `videos/templates/videos/`: templates styled with Pico CSS from a CDN.
- `/admin/` is the standard Django admin.

## Running it

Locally:

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

With Docker:

```bash
docker build -t videostore:latest .
docker run -p 8000:8000 videostore:latest
```

`docker compose up --build` starts three copies of the app on ports 8001, 8002 and 8003.

## CI/CD files

| File | What it does |
|---|---|
| `Dockerfile` | `python:3.11-slim`, installs `requirements.txt`, runs `manage.py runserver 0.0.0.0:8000` |
| `docker-compose.yaml` | three services (`movieapp1` to `movieapp3`) built from the same image |
| `Jenkinsfile` | checks out `master`, builds the image inside Minikube's Docker daemon (`minikube docker-env`) and applies the Kubernetes manifests |
| `Jenkins.txt` | an earlier pipeline that builds the image and replaces a plain `docker run` container |
| `deployment.yaml`, `service.yaml` | one-replica Deployment (`imagePullPolicy: Never`, so it uses the locally built image) behind a NodePort Service on port 80 |

The tracked `db.sqlite3` is an empty, already migrated database. It is kept because the container starts
`runserver` without running migrations first.

## Known issues

- The `Jenkinsfile` builds `mydjangoapp:latest` and waits on `deployment/mydjangoapp`, while
  `deployment.yaml` defines `videostore-deployment` using `videostore:latest`. The names need to match for
  the deploy stage to succeed.
- `ALLOWED_HOSTS` is empty, so with `DEBUG = True` Django only answers requests for localhost. Reaching the
  app through the Minikube NodePort needs the node IP added to `ALLOWED_HOSTS`.
- Set `DJANGO_SECRET_KEY` in the environment for anything beyond local use.
