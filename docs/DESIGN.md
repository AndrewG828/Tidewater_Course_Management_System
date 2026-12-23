# Design

- `src/app.py`: Flask routes under `/api/`, returning JSON.
- `src/db.py`: SQLAlchemy models `Course`, `User`, `Assignment`, `Submission`, with separate student and instructor join tables.
- SQLite at `instance/cms.db`; submission files go to the `cmssubmissionfiles` S3 bucket, configured through `.env`.
- `src/dockerfile` and `src/docker-compose.yml` map host port 80 to app port 8000.
- No authentication is implemented.

The README mentions Flask-JWT-Extended and PostgreSQL; neither is in the code or `requirements.txt`.
