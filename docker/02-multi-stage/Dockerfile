# =============================================================
# Multi-Stage Dockerfile
# Stage 1 : Builder  - installs dependencies (python:3.7 ~900MB)
# Stage 2 : Final    - runs the app         (python:3.7-slim ~150MB)
# Benefit : Final image is 6x smaller, no build mess included
# =============================================================


# -------------------------------------------------------------
# STAGE 1 — Builder
# Purpose : Install all dependencies using the full Python image
# This stage will be thrown away after build, not shipped
# -------------------------------------------------------------
FROM python:3.7 AS builder

WORKDIR /app

# Copy only requirements.txt first
# (better caching — pip install won't re-run unless requirements change)
COPY requirements.txt .

# Install dependencies into /install folder (not system-wide)
# --prefix=/install keeps packages isolated so we can cleanly copy
# them to the next stage without any pip cache or build garbage
RUN pip install --prefix=/install -r requirements.txt


# -------------------------------------------------------------
# STAGE 2 — Final
# Purpose : Lean runtime image, only contains what's needed to run
# Based on slim image (~150MB vs ~900MB full image)
# -------------------------------------------------------------
FROM python:3.7-slim

WORKDIR /app

# Copy installed packages from builder stage into system path
# Only the clean package files cross over — no pip cache or temp files
COPY --from=builder /install /usr/local

COPY . .

EXPOSE 80

CMD ["python", "run.py"]
