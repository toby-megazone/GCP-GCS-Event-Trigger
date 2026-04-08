# GCS Event Trigger - 배포 실습 기록

> 참고 Codelab: [Eventarc 및 Cloud Run Functions를 사용하여 Cloud Storage에서 이벤트 처리 트리거](https://codelabs.developers.google.com/triggering-cloud-functions-from-cloud-storage?hl=ko)
> 실습 일자: 2026-04-08

---

## 아키텍처 개요

```
이미지 업로드
    │
    ▼
Cloud Storage (upload 버킷)
    │  object.finalized 이벤트
    ▼
Eventarc 트리거
    │
    ▼
Cloud Run Function (process-thumbnails)
    ├── Vision API → 이미지 라벨 분석 (Food 여부 판별)
    ├── ImageMagick → 400x400 썸네일 생성
    ├── Cloud Storage (thumbnail 버킷) → 썸네일 업로드
    └── Menu Service → status 업데이트 (Ready / Failed)
```

---

## 사전 준비

### 환경변수 설정

```bash
export PROJECT_ID=$(gcloud config get-value project)
export PROJECT_NAME=$(gcloud config get-value project)
export PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --format='value(projectNumber)')
export REGION=us-east1
export UPLOAD_BUCKET_NAME=menu-item-uploads-$PROJECT_ID
export UPLOAD_BUCKET=gs://menu-item-uploads-$PROJECT_ID
export BUCKET_THUMBNAILS=gs://menu-item-thumbnails-$PROJECT_ID
export CF_SERVICE_ACCOUNT=thumbnail-service-sa
export MENU_SERVICE_URL=http://localhost  # Menu Service 미배포 시 임시값
```

> **주의:** Cloud Shell 세션이 재시작되면 환경변수가 초기화됩니다. 재시작 후 반드시 다시 설정해야 합니다.

### API 활성화

```bash
gcloud services enable \
    vision.googleapis.com \
    cloudfunctions.googleapis.com \
    pubsub.googleapis.com \
    cloudbuild.googleapis.com \
    logging.googleapis.com \
    eventarc.googleapis.com \
    artifactregistry.googleapis.com \
    run.googleapis.com \
    compute.googleapis.com \
    --quiet
```

---

## Cloud Storage 버킷 구성

```bash
# 버킷 생성
gcloud storage buckets create gs://menu-item-uploads-$PROJECT_ID --location=$REGION
gcloud storage buckets create gs://menu-item-thumbnails-$PROJECT_ID --location=$REGION

# 퍼블릭 읽기 권한 (테스트용)
gsutil iam ch allUsers:objectViewer $UPLOAD_BUCKET
gsutil iam ch allUsers:objectViewer $BUCKET_THUMBNAILS
```

---

## 서비스 계정 구성

```bash
# 서비스 계정 생성
gcloud iam service-accounts create ${CF_SERVICE_ACCOUNT}

# 역할 부여
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member "serviceAccount:${CF_SERVICE_ACCOUNT}@${PROJECT_ID}.iam.gserviceaccount.com" \
  --role "roles/artifactregistry.reader"

gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member "serviceAccount:${CF_SERVICE_ACCOUNT}@${PROJECT_ID}.iam.gserviceaccount.com" \
  --role "roles/storage.objectCreator"

gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member "serviceAccount:${CF_SERVICE_ACCOUNT}@${PROJECT_ID}.iam.gserviceaccount.com" \
  --role "roles/run.invoker"

gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member "serviceAccount:${CF_SERVICE_ACCOUNT}@${PROJECT_ID}.iam.gserviceaccount.com" \
  --role "roles/eventarc.eventReceiver"

# GCS 서비스 계정에 Pub/Sub 발행 권한
GCS_SERVICE_ACCOUNT=$(gsutil kms serviceaccount -p $PROJECT_NUMBER)

gcloud projects add-iam-policy-binding $PROJECT_NUMBER \
    --member "serviceAccount:$GCS_SERVICE_ACCOUNT" \
    --role "roles/pubsub.publisher"
```

---

## Cloud Run Function 배포

2세대 Cloud Run Functions는 `gcloud beta run deploy`로 배포합니다. `--function` 옵션으로 Functions Framework 진입점을 지정합니다.

```bash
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
```

> **참고:** `--build-service-account`는 기본 Compute 서비스 계정이 없는 프로젝트에서 필요합니다. (트러블슈팅 섹션 참고)

---

## Eventarc 트리거 생성

Cloud Run Function이 배포된 후 Eventarc 트리거를 별도로 생성합니다.

```bash
# Eventarc 서비스 계정에 GCS 접근 권한 부여
gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member "serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-eventarc.iam.gserviceaccount.com" \
    --role "roles/eventarc.serviceAgent"

gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member "serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-eventarc.iam.gserviceaccount.com" \
    --role "roles/storage.admin"

# 트리거 생성
gcloud eventarc triggers create process-thumbnails-trigger \
    --location=$REGION \
    --destination-run-service=process-thumbnails \
    --destination-run-region=$REGION \
    --event-filters="type=google.cloud.storage.object.v1.finalized" \
    --event-filters="bucket=$UPLOAD_BUCKET_NAME" \
    --service-account="${CF_SERVICE_ACCOUNT}@${PROJECT_ID}.iam.gserviceaccount.com"
```

---

## 테스트 결과

upload 버킷에 이미지를 업로드하여 엔드 투 엔드 동작을 검증했습니다.

### 테스트 1 - 음식 이미지 (1.jpg)

```
Event Type: google.cloud.storage.object.v1.finalized
Downloaded picture into /tmp/original/1.jpg
Created local thumbnail in /tmp/thumbnail/1.jpg
Uploaded thumbnail to Cloud Storage bucket gs://menu-item-thumbnails-ctu-gcp-dsa1-unit-sub

Vision API labels: Food, Ingredient, Cooking, Recipe, Stew, Curry, Comfort food, Meat, Staple food, Condiment
Menu Item status will be set to: Ready   ✓
```

### 테스트 2 - 음식이 아닌 이미지 (2.jpg, 시계 사진)

```
Event Type: google.cloud.storage.object.v1.finalized
Downloaded picture into /tmp/original/2.jpg
Created local thumbnail in /tmp/thumbnail/2.jpg
Uploaded thumbnail to Cloud Storage bucket gs://menu-item-thumbnails-ctu-gcp-dsa1-unit-sub

Vision API labels: Watch, Alarm clock, Clock, Close-up, Silver, Still life photography, Quartz clock, Alarm device, Carbon fibers
Menu Item status will be set to: Failed   ✓
```

> **참고:** 두 테스트 모두 마지막에 `ECONNREFUSED` 에러가 발생하는데, Menu Service가 배포되지 않아 생기는 정상적인 에러입니다. Codelab에서도 예고된 동작입니다.

---

## 파이프라인 동작 확인 결과

| 단계 | 상태 |
|---|---|
| GCS 이벤트 수신 (object.finalized) | ✓ |
| 이미지 다운로드 | ✓ |
| ImageMagick 400x400 썸네일 생성 | ✓ |
| 썸네일 버킷 업로드 | ✓ |
| Vision API 라벨 분석 | ✓ |
| Food 여부 판별 (Ready / Failed) | ✓ |
| Menu Service 업데이트 | - (미배포) |

---

## 트러블슈팅

### 1. Build service account does not exist

**에러:**
```
ERROR: Build service account projects/PROJECT_NUMBER/serviceAccounts/PROJECT_NUMBER-compute@developer.gserviceaccount.com does not exist.
```

**원인:** Cloud Build가 사용하는 기본 Compute 서비스 계정이 프로젝트에 생성되지 않은 상태.

**해결:**
```bash
# 방법 1: Compute Engine API 활성화 후 서비스 계정 강제 생성
gcloud services enable compute.googleapis.com --project=$PROJECT_ID
gcloud beta services identity create \
    --service=compute.googleapis.com \
    --project=$PROJECT_ID

# 방법 2 (방법 1이 안 될 경우): --build-service-account로 빌드 계정 직접 지정
gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member "serviceAccount:${CF_SERVICE_ACCOUNT}@${PROJECT_ID}.iam.gserviceaccount.com" \
    --role "roles/cloudbuild.builds.builder"

gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member "serviceAccount:${CF_SERVICE_ACCOUNT}@${PROJECT_ID}.iam.gserviceaccount.com" \
    --role "roles/logging.logWriter"

# 배포 시 --build-service-account 옵션 추가
--build-service-account="projects/${PROJECT_ID}/serviceAccounts/${CF_SERVICE_ACCOUNT}@${PROJECT_ID}.iam.gserviceaccount.com"
```

---

### 2. Eventarc PERMISSION_DENIED: storage.buckets.get

**에러:**
```
ERROR: PERMISSION_DENIED: Permission "storage.buckets.get" denied on Bucket "menu-item-uploads-..."
```

**원인:** Eventarc 서비스 계정(`gcp-sa-eventarc`)이 버킷을 검증할 권한이 없음.

**해결:**
```bash
gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member "serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-eventarc.iam.gserviceaccount.com" \
    --role "roles/eventarc.serviceAgent"

gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member "serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-eventarc.iam.gserviceaccount.com" \
    --role "roles/storage.admin"
```

---

### 3. Cloud Shell 세션 재시작으로 환경변수 초기화

**증상:** `--region`, `--project` 등 값이 비어서 명령어 실패.

**해결:** 환경변수를 `~/.bashrc`에 등록해두면 세션 재시작 시에도 자동으로 불러옵니다.

```bash
cat >> ~/.bashrc << 'EOF'
export PROJECT_ID=$(gcloud config get-value project)
export PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --format='value(projectNumber)')
export REGION=us-east1
export UPLOAD_BUCKET_NAME=menu-item-uploads-$PROJECT_ID
export BUCKET_THUMBNAILS=gs://menu-item-thumbnails-$PROJECT_ID
export CF_SERVICE_ACCOUNT=thumbnail-service-sa
EOF
```

---

## 배포된 리소스 목록

| 리소스 | 이름 |
|---|---|
| Cloud Run Service | `process-thumbnails` |
| Eventarc 트리거 | `process-thumbnails-trigger` |
| Cloud Storage (upload) | `menu-item-uploads-{PROJECT_ID}` |
| Cloud Storage (thumbnail) | `menu-item-thumbnails-{PROJECT_ID}` |
| 서비스 계정 | `thumbnail-service-sa@{PROJECT_ID}.iam.gserviceaccount.com` |

---

## 참고 링크

- [Codelab 원문](https://codelabs.developers.google.com/triggering-cloud-functions-from-cloud-storage?hl=ko)
- [cymbal-eats 원본 레포](https://github.com/GoogleCloudPlatform/cymbal-eats)
- [Cloud Run Functions 2세대 문서](https://cloud.google.com/functions/docs/concepts/version-comparison)
- [Eventarc 트리거 문서](https://cloud.google.com/eventarc/docs/run/create-trigger-storage-gcloud)
