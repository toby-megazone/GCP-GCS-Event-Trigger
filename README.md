# GCP-GCS-Event-Trigger

Eventarc 및 Cloud Run Functions를 사용하여 Cloud Storage에서 이벤트 처리 트리거

## 아키텍처

```
이미지 업로드 → Cloud Storage(upload 버킷)
                        │
                        ▼ object.finalized 이벤트
                    Eventarc 트리거
                        │
                        ▼
               Cloud Run Function (process-thumbnails)
              ┌─────────┼──────────┐
              ▼         ▼          ▼
         Vision API   썸네일 생성   Menu Service
        (라벨 분석)   → thumbnail   (상태 업데이트)
                        버킷 업로드
```

## 프로젝트 구조

```
GCP-GCS-Event-Trigger/
├── README.md
├── .env.example          # 환경변수 예시
├── .gitignore
├── deployment-log.md     # 배포 실습 기록 및 트러블슈팅
└── thumbnail/
    ├── package.json      # Node.js 의존성 정의
    └── index.js          # Cloud Run Function 메인 로직
```

## 처리 흐름

1. 이미지가 upload 버킷에 업로드됨
2. Eventarc가 `object.finalized` 이벤트를 감지하여 Cloud Run Function 트리거
3. Function이 Vision API에 라벨 분석 요청 (비동기)
4. upload 버킷에서 이미지 다운로드
5. ImageMagick으로 400x400 썸네일 생성
6. 썸네일을 thumbnail 버킷에 업로드
7. Vision API 응답에서 "Food" 라벨 확인 → status 결정 ("Ready" / "Failed")
8. Menu Service에 이미지 URL 및 status 업데이트 전송

## 배포 가이드

### 1. 환경변수 설정

```bash
export PROJECT_ID=$(gcloud config get-value project)
export PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --format='value(projectNumber)')
export REGION=us-east1
export UPLOAD_BUCKET_NAME=menu-item-uploads-$PROJECT_ID
export UPLOAD_BUCKET=gs://menu-item-uploads-$PROJECT_ID
export BUCKET_THUMBNAILS=gs://menu-item-thumbnails-$PROJECT_ID
export CF_SERVICE_ACCOUNT=thumbnail-service-sa
export MENU_SERVICE_URL=https://your-menu-service-url  # Menu Service 없으면 임시값 사용
```

> **주의:** Cloud Shell 세션이 재시작되면 환경변수가 초기화됩니다. `~/.bashrc`에 등록해두면 자동으로 불러옵니다.

### 2. API 활성화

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

### 3. Cloud Storage 버킷 생성

```bash
gcloud storage buckets create gs://menu-item-uploads-$PROJECT_ID --location=$REGION
gcloud storage buckets create gs://menu-item-thumbnails-$PROJECT_ID --location=$REGION
```

### 4. 서비스 계정 구성

```bash
gcloud iam service-accounts create ${CF_SERVICE_ACCOUNT}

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

# Cloud Build 권한 (기본 Compute 서비스 계정이 없는 프로젝트에서 필요)
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member "serviceAccount:${CF_SERVICE_ACCOUNT}@${PROJECT_ID}.iam.gserviceaccount.com" \
  --role "roles/cloudbuild.builds.builder"

gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member "serviceAccount:${CF_SERVICE_ACCOUNT}@${PROJECT_ID}.iam.gserviceaccount.com" \
  --role "roles/logging.logWriter"

# GCS 서비스 계정에 Pub/Sub 발행 권한
GCS_SERVICE_ACCOUNT=$(gsutil kms serviceaccount -p $PROJECT_NUMBER)

gcloud projects add-iam-policy-binding $PROJECT_NUMBER \
    --member "serviceAccount:$GCS_SERVICE_ACCOUNT" \
    --role "roles/pubsub.publisher"
```

### 5. Cloud Run Function 배포

2세대 Cloud Run Functions는 내부적으로 Cloud Run 위에서 동작합니다. `--function` 옵션으로 Functions Framework 진입점을 지정합니다.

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

### 6. Eventarc 트리거 생성

트리거 생성 전에 Eventarc 서비스 계정에 버킷 접근 권한을 부여해야 합니다.

```bash
# Eventarc 서비스 계정에 권한 부여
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

> 권한 오류가 나면 1~2분 기다렸다가 재시도합니다.

### 7. 테스트

upload 버킷에 이미지를 업로드하여 테스트:

```bash
gcloud storage cp <이미지파일>.jpg gs://menu-item-uploads-$PROJECT_ID
```

Cloud Run 로그에서 처리 결과 확인:

```bash
gcloud logging read "resource.type=cloud_run_revision AND resource.labels.service_name=process-thumbnails" --limit=20
```

## 참고

- [Codelab: Eventarc 및 Cloud Run Functions를 사용하여 Cloud Storage에서 이벤트 처리 트리거](https://codelabs.developers.google.com/triggering-cloud-functions-from-cloud-storage?hl=ko)
- [배포 실습 기록 및 트러블슈팅](deployment-log.md)
- [Cloud Run Functions 2세대 문서](https://cloud.google.com/functions/docs/concepts/version-comparison)
- [Eventarc 트리거 문서](https://cloud.google.com/eventarc/docs/run/create-trigger-storage-gcloud)
