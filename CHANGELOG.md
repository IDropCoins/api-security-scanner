# Changelog

All notable changes to the **API Security Scanner** project will be documented in this file.

## [1.0.1] - 2026-06-13

### Added
- Created comprehensive `.dockerignore` to streamline Docker build contexts.
- Added `docs/screenshots/` directory for visual user interface documentation.
- Added `SECURITY.md` for responsible vulnerability disclosure.
- Added `CONTRIBUTING.md` outlining project contribution guidelines.
- Added `frontend/.env.example` file for client environment variables.

### Changed
- Refactored production Docker composition to use `pnpm` instead of `npm ci` for frontend builds, aligning with dev configuration.
- Standardized database connection URLs in configuration templates.
- Moved local pre-commit checks (`mypy-check`, `pylint-check`) under `repo: local` in `.pre-commit-config.yaml` to fix structural hooks.
- Upgraded deprecated `datetime.utcnow()` references to `datetime.now(timezone.utc)` in backend authentication modules.
- Refactored `ReactQueryDevtools` in frontend component entry point to render only in development environment.
- Corrected HTML source entry point referencing the webmanifest path (`/manifest.json` → `/site.webmanifest`).

### Fixed
- Fixed typo in author name within `pyproject.toml` configuration.
- Removed duplicated `pylint-pydantic` entries in development dependencies.
- Synced frontend application version with the package release version (v1.0.1).

---

## [1.0.0] - 2025-10-15

### Added
- Initial release of the automated API Security Scanner.
- Integrated FastAPI backend routing framework.
- Created scanning modules targeting SQLi, Broken Authentication, IDOR, and Rate Limiting.
- Integrated React dashboard displaying active scans and threat statistics.
- Containerized infrastructure utilizing Docker Compose with PostgreSQL and Nginx.
