# Lab 5 - Dockerized Multi-Model AIoT Inference Service V4

Project nay xay dung mot AI inference service cho bai Lab 5, dong goi bang Docker va Docker Compose. Service su dung FastAPI de cung cap API suy luan cho du lieu cam bien AIoT va anh upload.

## Muc tieu

- Chay AI inference service tren local.
- Dong goi service bang Docker.
- Chay service bang Docker Compose.
- Kiem thu cac endpoint xu ly du lieu cam bien.
- Kiem thu endpoint phan loai anh bang model ONNX.
- Luu log ket qua inference trong thu muc `outputs/`.

## Cong nghe su dung

- Python
- FastAPI
- Uvicorn
- Docker
- Docker Compose
- ONNX Runtime
- SqueezeNet ONNX pretrained ImageNet-1K

## Cau truc thu muc

```text
app/                 Ma nguon FastAPI application
docs/                Tai lieu huong dan va ghi chu lab
models/              Thu muc chua model
models/vision/       Model ONNX va file nhan ImageNet
optional_examples/   Vi du bo sung
outputs/             Log ket qua inference
sample_images/       Anh mau de test upload
sample_requests/     JSON mau de test API sensor
scripts/             Script tai model va smoke test
tests/               Test cua project
Dockerfile           File build Docker image
docker-compose.yml   Cau hinh Docker Compose
requirements.txt     Danh sach thu vien Python
RUN_GUIDE.md         Huong dan chay nhanh
RUN_TEST_LOG.txt     Log test mau
```

## Cac endpoint chinh

```text
GET  /health
GET  /docs
GET  /model-info
GET  /vision/model-info
GET  /classify-image-demo
POST /detect-anomaly
POST /forecast
POST /predict-risk
POST /classify-image
POST /classify-image-annotated
```

## Chay local

### 1. Tao moi truong ao

```powershell
python -m venv .venv
.venv\Scripts\activate
```

### 2. Cai dat thu vien

```powershell
pip install -r requirements.txt
```

### 3. Tai model vision

```powershell
python scripts/download_vision_model.py
```

Sau khi tai model, can co cac file:

```text
models/vision/squeezenet1.1-7.onnx
models/vision/imagenet_classes.txt
```

### 4. Chay service

```powershell
uvicorn app.main:app --reload
```

Mo trinh duyet:

```text
http://127.0.0.1:8000/health
http://127.0.0.1:8000/docs
http://127.0.0.1:8000/classify-image-demo
```

## Chay bang Docker

Build image:

```powershell
docker build -t lab5-aiot-inference:v4 .
```

Chay container:

```powershell
docker run --rm --name lab5-aiot-api -p 8000:8000 `
  -v ${PWD}/outputs:/app/outputs `
  -v ${PWD}/models/vision:/app/models/vision `
  lab5-aiot-inference:v4
```

## Chay bang Docker Compose

```powershell
docker compose up --build
```

Dung service:

```powershell
docker compose down
```

## Smoke test

```powershell
python scripts/smoke_test_local.py
```

Ket qua mong doi:

```text
LOCAL_PIPELINE_TEST_PASS
```

## Ghi chu model

Project dung model `SqueezeNet ONNX pretrained ImageNet-1K` de demo phan loai anh. Model nay nhe, phu hop de chay CPU va minh hoa quy trinh dua model vao mot inference service.

Neu model chua co trong `models/vision/`, hay chay:

```powershell
python scripts/download_vision_model.py
```

## Tai lieu bo sung

Doc them cac file trong thu muc `docs/`, dac biet:

```text
docs/HUONG_DAN_CHAY_VA_QUAN_SAT.md
docs/DUONG_DI_MODEL_TRONG_THUC_TE.md
docs/docker_environment_comparison.md
docs/docker_desktop_gui_beginner.md
docs/docker_ubuntu_engine_beginner.md
docs/model_formats_for_students.md
docs/submission_checklist_v4.md
```

## Repository

GitHub repository:

```text
https://github.com/Anh-2005/lab5.git
```
