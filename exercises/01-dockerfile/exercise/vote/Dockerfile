# Base image
FROM python:3.14-slim

# Send logs straight to the console
ENV PYTHONUNBUFFERED=1

# Work directory
WORKDIR /app

# Copy and install requirements (cached unless they change)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy only the application code
COPY vote/ ./vote/

# Version shown on the page, given at build time
ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION

# Run as a non-root user
RUN useradd --uid 1000 --create-home appuser
USER 1000

EXPOSE 8080

# Check that the process answers (slim has no curl or wget)
# HEALTHCHECK CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/healthz', timeout=3)"]

CMD ["uvicorn", "vote.main:app", "--host", "0.0.0.0", "--port", "8080", "--workers", "2"]