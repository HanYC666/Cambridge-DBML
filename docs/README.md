# Project Documentation

- [Supported deployment methods](../README.md#choose-a-run-mode): Docker,
  standalone static hosting, native Go, Raspberry Pi Zero W, local frontend
  development, and the archived Flask app.
- [Docker deployment](../README.md#docker-deployment): the self-contained
  image on localhost port 8011, and the
  [minimal deployment](../README.md#minimal-docker-deployment-site-served-from-the-checkout)
  that serves the checkout on localhost port 8081, including Compose/plain
  Docker commands, updates, and verification.

- [Pi Zero W deployment](PI_ZERO_DEPLOY.md): clone, systemd service, updates, verification, and
  Cloudflare caching guidance for the native Go static server.
- [Static migration plan](static-migration-plan.md): the completed design and
  compatibility record for the browser-only application.
