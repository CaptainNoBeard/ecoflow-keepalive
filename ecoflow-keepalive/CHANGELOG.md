# Changelog

## 1.0.5
- Use prebuilt images from GHCR instead of building locally. Home Assistant no longer stores the add-on image (about 940 MB) in every backup.

## 1.0.4
- Removed deprecated `build.yaml` to silence Supervisor warnings.
- Fixed version consistency.

## 1.0.3
- Restored `console.error` for error output channels to fix Home Assistant log viewer issues.

## 1.0.2
- Implemented ISO-style (YYYY-MM-DD HH:mm:ss) local timestamps in logs.
- Re-enabled stylesheets in headless mode to fix session stability issues.
- Optimized internal logging.

## 1.0.1
- Added .gitignore to keep the repository clean.
- Updated Playwright dependency version constraint.
- Improved session management in `keepalive.js`.

## 1.0.0
- Initial release: Headless keep-alive for EcoFlow user portal.
