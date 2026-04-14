# =============================================================
# Simple Single-Stage Dockerfile
# Base image: python:3.7 (~900MB)
# Note: Not recommended for production (larger image size)
# =============================================================

FROM python:3.7

WORKDIR /app

COPY . .

RUN pip install -r requirements.txt

EXPOSE 80

CMD ["python", "run.py"]
