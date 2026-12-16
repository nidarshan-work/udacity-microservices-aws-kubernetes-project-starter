# Use Python 3.10-slim to match the workspace Python runtime
FROM python:3.10-slim

WORKDIR /app

# Install build tools and libpq headers needed to build PostgreSQL drivers
RUN apt-get update -y \
    && apt-get install -y --no-install-recommends build-essential libpq-dev \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

# Upgrade packaging tools and install dependencies without retaining pip cache
RUN pip install --no-cache-dir --upgrade pip setuptools wheel \
    && pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5153

CMD ["python3", "app.py"]