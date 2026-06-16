# GCP Account Setup & Environment Configuration

> **Date:** 2026-06-17
> **Status:** Account creation phase
> **Engineer:** Damon Matthewson

---

## Step 1: Create Google Cloud Account

**What you need:**
- Your Google account (Gmail): `damonmatthewsonnow@gmail.com`
- A credit card (for identity verification — Google won't charge without your permission)

**Steps:**
1. Go to [https://console.cloud.google.com](https://console.cloud.google.com)
2. Sign in with your Gmail account
3. Click **"Get started for free"** or **"Start free trial"**
4. Accept the Terms of Service
5. Enter your billing information (credit card required for identity verification)
   - **Important:** You get **$300 in free credits** for 90 days
   - Google does **NOT** auto-charge when credits expire — you must manually upgrade to paid billing
6. Select or create a project (name it something like `mca-ml-certification`)

---

## Step 2: Verify Free Tier Status

After account creation, confirm:
- [ ] **$300 free credit** is active in Billing → Account management
- [ ] **No auto-billing** is enabled (check Billing → Budgets & alerts)
- [ ] Project `mca-ml-certification` is created and selected

---

## Step 3: Install gcloud CLI (Command Line Interface)

This is how you'll interact with GCP from your terminal. Required for all labs and projects.

### Linux (Your server):
```bash
curl https://sdk.cloud.google.com | bash
exec -l $SHELL
gcloud init
```

### macOS:
```bash
curl https://sdk.cloud.google.com | bash
exec -l $SHELL
gcloud init
```

### Windows:
Download installer: [https://cloud.google.com/sdk/docs/install](https://cloud.google.com/sdk/docs/install)

After installation, run:
```bash
gcloud init
```

This will:
- Log you in with your Google account
- Select your default project (`mca-ml-certification`)
- Set your default region (choose `us-central1` for free tier optimization)

---

## Step 4: Enable Required APIs

The ML Engineer certification requires these APIs. Enable them now:

```bash
gcloud services enable aiplatform.googleapis.com      # Vertex AI
gcloud services enable bigquery.googleapis.com         # BigQuery
gcloud services enable storage.googleapis.com          # Cloud Storage
gcloud services enable compute.googleapis.com         # Compute Engine
gcloud services enable container.googleapis.com       # GKE / Cloud Run
gcloud services enable monitoring.googleapis.com      # Cloud Monitoring
gcloud services enable logging.googleapis.com         # Cloud Logging
```

---

## Step 5: Verify Installation

```bash
# Check gcloud version
gcloud version

# Check authenticated account
gcloud auth list

# Check active project
gcloud config get-value project

# Check enabled APIs
gcloud services list --enabled
```

---

## Next Steps After Setup

1. **Confirm completion** — Reply "done" when you've completed Steps 1-5
2. **I'll commit this setup** to the repository as `labs/00-gcp-setup/README.md`
3. **We'll start Phase 1:** GCP Fundamentals & Cloud Architecture

---

## Resources

- [Google Cloud Free Tier FAQ](https://cloud.google.com/free/docs/free-cloud-features)
- [gcloud CLI Cheat Sheet](https://cloud.google.com/sdk/docs/cheatsheet)
- [Vertex AI Documentation](https://cloud.google.com/vertex-ai/docs/start/introduction-unified-platform)

---

*Last updated: 2026-06-17*
