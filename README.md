<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://prettygit.com/api/repo-card?type=hero&amp;skin=th-api&amp;owner=azzyroboyz&amp;repo=be-events&amp;title=Be+Events&amp;tagline=Backend+berbasis+Django+REST+Framework%0Auntuk+pengelolaan+agenda+dan+kegiatan%0Akebudayaan+Kementerian+Kebudayaan.&amp;scheme=dark" />
    <img src="https://prettygit.com/api/repo-card?type=hero&amp;skin=th-api&amp;owner=azzyroboyz&amp;repo=be-events&amp;title=Be+Events&amp;tagline=Django+REST+API+for+managing%0Acultural+events+and+activities+for%0Athe+Ministry+of+Culture.&amp;scheme=light" alt="Be Events" width="100%" />
  </picture>
</p>

## 🛠️ Tech Stack

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/Django_REST_Framework-A30000?style=for-the-badge&logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" />
</p>

## ⚡ Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/azzyroboyz/be-events.git
cd be-events
```

### 2. Create a Virtual Environment

```bash
python3 -m venv venv
```

Activate the virtual environment:

**Linux / macOS**

```bash
source venv/bin/activate
```

**Windows (Command Prompt)**

```cmd
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment

```bash
cp .env.example .env
```

Update the `.env` file according to your local environment
and database configuration.

### 5. Apply Database Migrations

```bash
python manage.py migrate
```

### 6. Create Administrator Account (Optional)

```bash
python manage.py createsuperuser
```

### 7. Seed Initial Event Data (Optional)

```bash
python manage.py seed_events
```

### 8. Run Development Server

```bash
python manage.py runserver 0.0.0.0:8002
```

The application will be available at:

```text
http://localhost:8002/
```

> [!NOTE]
> Be Events uses port `8002` to avoid conflicts with
> Be Content on port `8001` and the frontend on port `3000`.

---

## 🔑 Environment Variables

Configure the following environment variables in your `.env` file.

| Variable | Description |
| :--- | :--- |
| `DJANGO_SECRET_KEY` | Django application secret key |
| `DJANGO_DEBUG` | Enable or disable debug mode |
| `DJANGO_ALLOWED_HOSTS` | List of allowed hostnames |
| `USE_SQLITE` | Enable SQLite database |
| `POSTGRES_DB` | PostgreSQL database name |
| `POSTGRES_USER` | PostgreSQL username |
| `POSTGRES_PASSWORD` | PostgreSQL password |
| `POSTGRES_HOST` | PostgreSQL database host |
| `POSTGRES_PORT` | PostgreSQL database port |
| `CORS_ALLOWED_ORIGINS` | Allowed frontend origins |

### Example Configuration

```env
DJANGO_SECRET_KEY=your-generated-secret-key
DJANGO_DEBUG=True
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1

USE_SQLITE=True

POSTGRES_DB=be_events
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your-secure-password
POSTGRES_HOST=localhost
POSTGRES_PORT=5432

CORS_ALLOWED_ORIGINS=http://localhost:3000
```

For PostgreSQL, change `USE_SQLITE` to `False` and ensure
the configured PostgreSQL database exists and is accessible.

> [!IMPORTANT]
> Never commit your `.env` file or expose sensitive credentials
> to a public repository.
> Set `DJANGO_DEBUG=False` in production and use a dedicated
> database configuration for Be Events.

---

## 📦 Key Dependencies

| Package | Version |
| :--- | :--- |
| Django | `5.2.7` |
| Django REST Framework | `3.16.1` |
| drf-spectacular | `0.28.0` |
| django-cors-headers | `4.7.0` |
| psycopg[binary] | `3.2.9` |

All dependencies are available in the `requirements.txt` file.

---

## 📁 Project Structure

```text
be-events/
├── .env.example
├── Dockerfile
├── compose.yaml
├── config/
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── docker-entrypoint.sh
├── events/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── management/
│   │   ├── __init__.py
│   │   └── commands/
│   │       ├── __init__.py
│   │       ├── seed_events.py
│   │       └── wait_for_db.py
│   ├── migrations/
│   │   ├── 0001_initial.py
│   │   └── __init__.py
│   ├── models.py
│   ├── serializers.py
│   ├── urls.py
│   └── views.py
├── manage.py
├── requirements.txt
└── sonar-project.properties
```

---

## 🛠️ Development Setup

### Prerequisites

Before running the application, make sure the following tools
are installed on your system:

- Python 3.10 or higher
- Git
- PostgreSQL (optional when using SQLite)
- Docker (for container-based development)
- Docker Compose

### Generate Django Secret Key

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Copy the generated secret key into your `.env` file.

### Database Migration

Apply existing database migrations:

```bash
python manage.py migrate
```

Generate new migrations only when modifying database models:

```bash
python manage.py makemigrations
python manage.py migrate
```

### Seed Initial Event Data

```bash
python manage.py seed_events
```

### Django System Check

```bash
python manage.py check
```

### Run Development Server

```bash
python manage.py runserver 0.0.0.0:8002
```

---

## 🔌 Service Port Configuration

The services are configured to use different host ports
to prevent conflicts when running simultaneously.

| Service | Host Port | Local Address |
| :--- | :---: | :--- |
| Frontend Kebudayaan | `3000` | `http://localhost:3000` |
| Be Content | `8001` | `http://localhost:8001` |
| Be Events | `8002` | `http://localhost:8002` |
| PostgreSQL | `5432` | `localhost:5432` |

Be Content and Be Events can use the same PostgreSQL server
with separate database names.

| Service | Database Name |
| :--- | :--- |
| Be Content | `be_content` |
| Be Events | `be_events` |

> [!NOTE]
> Both backend services may use the same internal container port
> as long as their published host ports are different.

---

## 🐳 Docker Setup

<p align="left">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
</p>

### Using Docker Compose (Recommended)

Clone the repository:

```bash
git clone https://github.com/azzyroboyz/be-events.git
cd be-events
```

Configure environment variables:

```bash
cp .env.example .env
```

Make sure the Be Events service in `compose.yaml`
uses the following port mapping, assuming the application
listens on port `8000` inside the container:

```yaml
ports:
  - "8002:8000"
```

If PostgreSQL is running as a service in the same Compose
network, configure `POSTGRES_HOST` with the database
service name instead of `localhost`.

Validate the Docker Compose configuration:

```bash
docker compose config --quiet
```

Build and start the containers:

```bash
docker compose up -d --build
```

Check container status:

```bash
docker compose ps
```

Monitor application logs:

```bash
docker compose logs -f
```

Restart the containers:

```bash
docker compose restart
```

Stop the containers:

```bash
docker compose down
```

### Using Docker CLI

Build the Docker image:

```bash
docker build -t be-events .
```

Run the Docker container:

```bash
docker run -d \
  --name be-events \
  --env-file .env \
  --restart unless-stopped \
  -p 8002:8000 \
  be-events
```

Check the running container:

```bash
docker ps
```

View application logs:

```bash
docker logs -f be-events
```

Restart the container:

```bash
docker restart be-events
```

Stop and remove the container:

```bash
docker stop be-events
docker rm be-events
```

The application will be accessible at:

```text
http://localhost:8002/
```

> [!NOTE]
> The host port is `8002`, while the assumed internal
> container port is `8000`.
> Make sure the internal port matches the application startup
> command defined in the Dockerfile or Compose configuration.

---

## 🚢 Deployment

### Deploy with Docker Compose

Update the repository and rebuild the services:

```bash
git pull origin main
docker compose up -d --build
docker compose ps
```

### Deploy with Docker Image

Build the production image:

```bash
docker build -t be-events:latest .
```

Remove the previous container if it exists:

```bash
docker rm -f be-events
```

Run the updated container:

```bash
docker run -d \
  --name be-events \
  --env-file .env \
  --restart unless-stopped \
  -p 8002:8000 \
  be-events:latest
```

### Production Checklist

- [ ] Set `DJANGO_DEBUG=False`
- [ ] Configure `DJANGO_ALLOWED_HOSTS`
- [ ] Generate a secure Django secret key
- [ ] Configure a dedicated PostgreSQL database
- [ ] Configure CORS allowed origins
- [ ] Apply database migrations
- [ ] Configure persistent database storage
- [ ] Ensure port `8002` is available
- [ ] Configure reverse proxy and HTTPS
- [ ] Use a production-grade WSGI/ASGI server
- [ ] Configure application monitoring
- [ ] Configure automated database backups

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://prettygit.com/api/repo-card?type=languages&amp;skin=th-api&amp;owner=azzyroboyz&amp;repo=be-events&amp;scheme=dark" />
    <img src="https://prettygit.com/api/repo-card?type=languages&amp;skin=th-api&amp;owner=azzyroboyz&amp;repo=be-events&amp;scheme=light" alt="Repository Languages" width="100%" />
  </picture>
</p>

<p align="center">
  <sub>Backend Events API — Kementerian Kebudayaan</sub>
</p>

<p align="right">
  <sub>Made with <a href="https://prettygit.com">PrettyGit</a></sub>
</p>
