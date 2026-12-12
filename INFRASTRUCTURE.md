# Portfolio Infrastructure Contract (Canonical)

**Last Verified:** 2026-12-12
**Classification:** `MIGRATED`
**Purpose:** Personal & engineering portfolio web application (portfolio.d2ryf.com).
**GCP Project(s):** `d2r-management`, `d2r-portfolio`

---

## 1. Verified Current Architecture

| Layer | Provider / Service | Resource / Details | Status |
| :--- | :--- | :--- | :--- |
| Application Hosting | Google Cloud Run | portfolio-staging (us-central1, in d2r-management) | `ACTIVE` |
| Secrets | Google Secret Manager | PUBLIC_CONTACT_EMAIL (in d2r-management) | `ACTIVE` |
| CI/CD | GitHub Actions | .github/workflows/ci.yml | `ACTIVE` |

---

## 2. Retired / Superseded Providers

- **Vercel** (`RETIRED_DISCONNECTED`): Migrated to Cloud Run `portfolio-staging` (`portfolio.d2ryf.com` CNAMEs to `ghs.googlehosted.com`). Git integration disconnected and Preview Branch Tracking disabled.

---

## 3. Verification & Deployment Procedures

- Staging URL: `https://portfolio-staging-3cr4va2cta-uc.a.run.app` (HTTP 200 verified). No database.

---

## 4. Required Environment Variable Names (No Values)

- `PUBLIC_CONTACT_EMAIL`

---

## 5. Evidence & Migration History

- gcloud run services list --project=d2r-management

---

## 6. Unresolved Questions / Limitations

- `d2r-portfolio` GCP project is currently unused/reserved.
