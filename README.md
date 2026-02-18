# AI Experts Assignment (Python)

This assignment evaluates the ability to:

- set up a small Python project to run reliably (locally + in Docker),
- pin dependencies for reproducible installs,
- write focused tests to reproduce a bug,
- implement a minimal, reviewable fix.

## Running Tests Locally

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Run the test suite:
   ```bash
   pytest -v
   ```

## Running Tests with Docker

1. Build the Docker image:
   ```bash
   docker build -t ai-experts-assignment .
   ```

2. Run the tests inside the container:
   ```bash
   docker run --rm ai-experts-assignment
   ```

## What was done

### 1) Dockerfile
Created a `Dockerfile` that installs dependencies from `requirements.txt` and runs `pytest -v` by default in a clean, non-interactive environment.

### 2) requirements.txt
Created `requirements.txt` with all dependencies pinned to exact versions (`package==x.y.z`).

### 3) Bug Fix
A bug was found in `app/http_client.py` in the `request()` method. When `oauth2_token` was a `dict` (not a proper `OAuth2Token` instance), the refresh condition was not triggered and no `Authorization` header was set. The fix adds a `not isinstance(self.oauth2_token, OAuth2Token)` check so any non-`OAuth2Token` value triggers a refresh.

See `Explanation.md` for full details.

### 4) EXPLANATION.md
Created `Explanation.md` with a full description of the bug, its cause, the fix, and an uncovered edge case.
