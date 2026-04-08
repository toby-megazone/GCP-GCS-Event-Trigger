# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

GCP Cloud Run Function that processes images uploaded to Cloud Storage. Triggered via Eventarc on `object.finalized` events. Written in Node.js (CommonJS).

## Architecture

Upload bucket → Eventarc trigger → Cloud Run Function (`process-thumbnails`) which:
1. Calls Vision API for label detection (async)
2. Downloads image and creates 400x400 thumbnail via ImageMagick
3. Uploads thumbnail to a separate bucket
4. Checks Vision API response for "Food" label → sets status "Ready" or "Failed"
5. Updates Menu Service via REST API (GET then PUT)

The function entry point is `process-thumbnails` registered via `@google-cloud/functions-framework` CloudEvent handler in `thumbnail/index.js`.

## Commands

```bash
# Install dependencies
cd thumbnail && npm install

# Set required environment variables (see .env.example)
export PROJECT_ID=$(gcloud config get-value project)
export REGION=us-east1
export BUCKET_THUMBNAILS=gs://menu-item-thumbnails-$PROJECT_ID
export CF_SERVICE_ACCOUNT=thumbnail-service-sa
export MENU_SERVICE_URL=<your-menu-service-url>

# Deploy to Cloud Run
gcloud beta run deploy process-thumbnails \
    --source=thumbnail \
    --function process-thumbnails \
    --region $REGION \
    --base-image google-22-full/nodejs20 \
    --no-allow-unauthenticated \
    --project=$PROJECT_ID \
    --service-account="${CF_SERVICE_ACCOUNT}@${PROJECT_ID}.iam.gserviceaccount.com" \
    --build-service-account="projects/${PROJECT_ID}/serviceAccounts/${CF_SERVICE_ACCOUNT}@${PROJECT_ID}.iam.gserviceaccount.com" \
    --set-env-vars=BUCKET_THUMBNAILS=$BUCKET_THUMBNAILS,MENU_SERVICE_URL=$MENU_SERVICE_URL \
    --max-instances=1 \
    --quiet

# Test by uploading an image
gcloud storage cp <image>.jpg gs://menu-item-uploads-$PROJECT_ID

# Check logs
gcloud logging read "resource.type=cloud_run_revision AND resource.labels.service_name=process-thumbnails" --limit=20
```

## Key Environment Variables

- `BUCKET_THUMBNAILS` - GCS bucket URI for thumbnail output (e.g. `gs://menu-item-thumbnails-<project-id>`)
- `MENU_SERVICE_URL` - Base URL of the Menu Service Cloud Run endpoint

## Dependencies

Runtime requires ImageMagick (available in `google-22-full/nodejs20` base image). Key npm packages: `@google-cloud/functions-framework`, `@google-cloud/storage`, `@google-cloud/vision`, `imagemagick`, `bluebird`, `axios`.

## Important Notes

- File names uploaded must be numeric (parsed as menu item ID via `parseInt(path.parse(file.name).name)`) — non-numeric names are silently skipped
- The `.gitignore` excludes all `*.json` files except `package.json` to prevent committing GCP service account keys
- No test suite exists yet — the function is tested by uploading images to GCS and checking Cloud Run logs
- This is part of the larger Cymbal Eats system (menu-service, etc.)
