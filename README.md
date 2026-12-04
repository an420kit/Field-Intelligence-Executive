# Retail Shelf Intelligence

A mobile-responsive frontend preview for a multi-company retail execution platform.

## Repository and security notice
This repository is currently public. It contains only generic demo UI and fictional sample records. Do not commit customer purchase orders, invoices, employee data, API keys, passwords, or production exports here. The uploaded PO PDFs are intentionally excluded.

## Current preview
- Responsive admin workspace
- Company registry and activation-control UI preview
- Configurable reporting hierarchy: Company Admin → Pan India → Region → State → FO/SO → Supervisor → Promoter
- Store directory
- PO register preview
- Shelf audit workflow preview
- PWA manifest and service worker

## Run locally
Serve this directory over HTTP (service workers require localhost or HTTPS):
```bash
python -m http.server 8000
```
Open http://localhost:8000.

## GitHub Pages preview
Repository Settings → Pages → Deploy from branch → `main` → `/ (root)`.
This publishes the demo frontend only. It is not a production deployment and must not be used for real company records.

## Not yet production-connected
- Secure authentication and server-side role/tenant authorization
- Database provisioning, migrations and row-level security validation
- Company creation, activation/deactivation and seat-limit enforcement
- Private PO/invoice document storage and OCR review workflow
- Invoice vs actual supply reconciliation
- GPS attendance and offline synchronization
- Camera-based shelf recognition and facing detection
- Production hosting, monitoring, backups and device testing

## Backend foundation
The `supabase/migrations` directory contains the initial tenant-aware database schema. Review and test it in a private staging project before using real data. Provision the platform owner and company administrators through a trusted server-side process; never expose service-role credentials in browser code.

## Uploaded PO samples
The three user-provided PDFs are not committed to this repository because the repository is public. Their OCR output must be reviewed against the source documents and imported into a private tenant database only after the tenant's identity and permissions are verified.
