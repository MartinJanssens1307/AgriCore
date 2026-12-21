# Development setup

This guide documents AgriCore's current, verified development workflow: VS Code Dev Containers with Docker Desktop. It is the only setup the project owner has personally used and validated. Native setup instructions are intentionally omitted rather than presented as a tested alternative.

## Prerequisites

- Docker Desktop, running before opening the development container.
- Visual Studio Code.
- The **Dev Containers** extension for VS Code.
- Git, to clone the repository.

On Windows, use a WSL/Linux filesystem location for the repository rather than a Windows-mounted path. This improves file performance and helps Tailwind's file watcher detect changes reliably.

## First-time setup

1. Clone the repository and open its folder in VS Code.
2. When prompted, choose **Reopen in Container**. If the prompt does not appear, run **Dev Containers: Reopen in Container** from the Command Palette.
3. Wait for the development container to build. The Dev Container uses Docker Compose to start the application and PostgreSQL services. Its post-create command installs Python and Node dependencies.
4. The Django development server starts automatically when the container attaches. Open [http://localhost:8000](http://localhost:8000).
5. In a VS Code terminal connected to the container, apply database migrations:

   ```bash
   python manage.py migrate
   ```

   Repeat this after pulling changes that add or update migrations.

## Daily development

### Django server

The Dev Container starts `python manage.py runserver 0.0.0.0:8000` on attach. If you stop that terminal process, restart it from a container terminal:

```bash
python manage.py runserver 0.0.0.0:8000
```

### Tailwind CSS

CSS watch is optional if you are not changing templates or styles. To rebuild the CSS automatically as you edit files, open a second VS Code terminal in the container and run:

```bash
npm run css:watch
```

For a one-time CSS build instead:

```bash
npm run css:build
```

### Tests and admin account

Run the Django test suite from a container terminal:

```bash
python manage.py test
```

To create a local Django admin account:

```bash
python manage.py createsuperuser
```

Then visit [http://localhost:8000/admin/](http://localhost:8000/admin/).

## Configuration and data

- The Dev Container uses the PostgreSQL service in `docker-compose.yml`.
- `DEBUG=1`, the database URL, and local host settings are supplied by the Compose configuration. No separate `.env` setup is required for this workflow.
- Compose database credentials are local development defaults only. Do not reuse them for a public or production database.
- The Compose PostgreSQL data is stored in the `postgres_data` named volume and persists when containers stop.

## Common workflow checks

- **The site does not load:** make sure Docker Desktop is running and the VS Code window is attached to the Dev Container. Check the Django terminal for errors.
- **Database tables are missing:** run `python manage.py migrate` in a container terminal.
- **CSS changes do not appear:** start `npm run css:watch` in a second container terminal and keep it running. On Windows, confirm the repository is in the WSL/Linux filesystem rather than under a Windows-mounted path.
- **Tests fail after pulling changes:** apply migrations, then rerun `python manage.py test`.

## Production status

### Recommended hosting for the proof of concept

Keep the existing Render deployment and upgrade both the web service and PostgreSQL to paid plans. This avoids moving the application for 1–10 users: a paid web service does not spin down when idle, and paid PostgreSQL does not have the free database's 30-day expiration. This is a single-instance setup, not high availability, and its capacity should be monitored rather than assumed.

Render's [published example](https://render.com/hosting/postgresql), checked 21 December 2026, is **$14.50/month**: $7 for a Starter web service, $6 for database compute, and $1.50 for 5 GB of database storage, on a free Hobby workspace. This excludes taxes, overages and any other paid resources; check the current prices and limits before upgrading. A VPS may cost less but requires managing the operating system, database, security, and backups. Usage-based services such as [Railway](https://docs.railway.com/pricing) may also cost less, but their final bill depends on usage and backup choices.

### Upgrade the existing deployment

These steps require access to the Render dashboard and billing; a repository change alone cannot upgrade the live services.

1. Schedule a maintenance window and stop normal user writes to the app and any other database clients. Before changing plans, export the existing database with `pg_dump` using Render's external connection details, and securely store the dump outside Render and Git. Test restoring it to a **separate, disposable** PostgreSQL database; never test a restore against the live database. See Render's [backup and recovery guide](https://render.com/docs/postgresql-backups). Free databases do not have Render-managed backups. If the free database has already expired, it is inaccessible until upgraded; check the grace-period rules below first.
2. In Render, upgrade the existing PostgreSQL database to a paid compute plan and the existing web service to Starter or another paid plan. Confirm the price, provisioned storage, and any downtime in the dashboard before accepting. Upgrading the existing database avoids copying data or changing its URL. If the free database has already expired, consult [Render's expiration and grace-period rules](https://render.com/docs/free) immediately.
3. Check the web service configuration:
   - Runtime: Python. Build command: `bash build.sh`; start command: `gunicorn farmerp.wsgi:application --bind 0.0.0.0:$PORT`. The build script installs dependencies, builds CSS, collects static files, and applies database migrations; back up the database before deployments that change the schema.
   - Set `DEBUG=False`, retain the existing secret `SECRET_KEY`, and set `ALLOWED_HOSTS` to the actual Render and custom domain hostnames, separated by commas. Keep secrets in Render's environment settings, not in Git.
   - Set `DATABASE_URL` to the paid database's internal connection URL. Keep the web service and database in the same Render region. Do not remove this variable: the application otherwise falls back to local SQLite.
   - Confirm the custom domain's DNS and HTTPS certificate in Render. The existing `agricore.be` and `www.agricore.be` hosts are also allowed by the application settings.
4. Deploy, then verify the HTTPS site, login, CSS, and representative existing records using a test account. Confirm that the database is paid and the site remains responsive after an idle period. Resume normal user access only after the data checks pass; retain the backup for rollback.

### Operations and launch checks

- Paid Render PostgreSQL offers [point-in-time recovery](https://render.com/docs/postgresql-backups); verify its retention and periodically test a restore to a separate database. Also retain independently stored, protected database exports according to the project's recovery needs.
- Monitor uptime, database storage and memory, application errors, and billing. The smallest plans are a starting point, not a guarantee of performance.
- Before handling real user data, review Django's [deployment checklist](https://docs.djangoproject.com/en/stable/howto/deployment/checklist/), run `python manage.py check --deploy` with production settings, and address its warnings, including HTTPS and secure cookies. Review access controls and data protection separately; paid hosting alone does not make the application production-ready.
