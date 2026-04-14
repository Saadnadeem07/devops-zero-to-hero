# 01 — Simple Dockerfile

A single-stage Dockerfile using `python:3.7` as the base image.

**Concepts:** `FROM`, `WORKDIR`, `COPY`, `RUN`, `EXPOSE`, `CMD`.

**Trade-off:** simple to write, but the final image is large (~900MB) because it ships the full Python image plus build tooling. See [02-multi-stage](../02-multi-stage/) for the production-friendly version.
