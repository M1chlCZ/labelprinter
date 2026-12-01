# Changelog

All notable changes to this project are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project uses semantic versioning.

## [0.2.0] - 2026-12-12

### Added

- `GET /jobs/{uuid}` returns the stored receipt for an idempotency key, or
  `404` when the key is unknown. A client that timed out can reconcile
  without printing again.
- `GET /healthz` reports whether the receipt database and the `lp` client are
  available. It needs no token and returns no secrets.
- `Spooler.lookup` and `Spooler.healthy` expose both checks to tests and
  embedders.

### Fixed

- PDF normalization works with pypdf 7, which removed
  `PageObject.replace_contents` for pages that are not attached to a writer.
  The source page is now cloned into a writer before rotation is applied.
- The SQLite connection accepts calls from the server thread, so a receipt
  lookup or a health check cannot fail with a thread-affinity error.

## [0.1.0] - 2026-10-13

Initial release: authenticated HTTPS PDF-in/CUPS-out bridge with idempotency
receipts, single-label normalization, TLS 1.2+, a hardened systemd unit and
the PC43t filter bundle.
