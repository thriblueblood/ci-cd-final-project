# CI/CD Final Project: Counter Microservice

Final project for the IBM "Continuous Integration and Continuous Delivery (CI/CD)" course (Option A: Python).

## Project overview
A RESTful counter microservice with a full CI/CD pipeline:

- **CI (GitHub Actions):** `.github/workflows/workflow.yml` runs flake8 linting and nose unit tests on every push and pull request to `main`.
- **CD (OpenShift Pipelines / Tekton):** `.tekton/tasks.yml` defines the `cleanup` and `nose` tasks. The pipeline runs cleanup, git-clone, flake8, nose, buildah (image build), and deploys to the OpenShift cluster.

## Tech stack
Python 3.9, Flask, flake8, nose, GitHub Actions, Tekton, OpenShift, buildah