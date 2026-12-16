# Use a slim Python 3.10 image matching the workspace runtime version
FROM python:3.10-slim

WORKDIR /app

# Install build tools and libpq headers required by psycopg2 / PostgreSQL client libraries
RUN apt-get update -y \
    && apt-get install -y --no-install-recommends build-essential libpq-dev \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

# Upgrade packaging tools and install dependencies without keeping pip cache
RUN pip install --no-cache-dir --upgrade pip setuptools wheel \
    && pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5153

CMD ["python3", "app.py"]