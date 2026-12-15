# 🧠 V-MAP

비조영 뇌종양 MRI 기반 가상 조영증강 MRI 생성 및 비교·시각화 웹 시스템입니다.

<img width="1613" height="1152" alt="4" src="https://github.com/user-attachments/assets/ab1f7020-2ecb-4255-b8b9-49d8075a00a6" />

- **조직 / 기간:** MediCore (2026-1 캡스톤디자인 I) · `2026.03 – 2026.06`
- **역할:** PM, 결과 비교·시각화, UI 설계·구현
- **모델:** U-Net (분할), Pix2pixGAN (조영 변환)

---

## 🛠️ Tech Stack

| 구분 | 항목 |
| --- | --- |
| **언어** | Python, Java, HTML |
| **툴 / 환경** | Google Colab, Jupyter Notebook, Chrome / Edge |
| **기술** | PyTorch, CLAHE, U-Net, Pix2pixGAN, 결과 비교 뷰어 |

---

## 🔄 Pipeline & Flow

### 1. 파이프라인
<img width="4344" height="1971" alt="1" src="https://github.com/user-attachments/assets/410fda0a-222e-415e-8a4a-0f2a694f517c" />

- **1단계:** 비조영 MRI(`Pre`) → **U-Net** → 마스크(`Pred Mask`)
- **2단계:** `Pre` + `Pred Mask` → **Generator** → 가상 조영 MRI(`Pred_Post`)
- **학습:** Global/Local PatchGAN + 종양 주변(`Ring ROI`) + `Weighted L1` → `L_G_total`

### 2. 흐름도
<img width="1095" height="744" alt="그림6" src="https://github.com/user-attachments/assets/d2391ecd-6453-4712-ab10-5c2bf0f77794" />

- **UI:** 실행 → 환자 정보·MRI 폴더 업로드 → 분석 요청 → 시각화
- **서버 / 모델:** 요청 수신·로딩 → `CLAHE` → `U-Net`(`MASK`) → `Pix2PixGAN` → 조영 MRI 생성

---

## 🏗️ Architecture
<img width="1263" height="1073" alt="3" src="https://github.com/user-attachments/assets/612a3679-3ced-4805-80f7-1ba9f0cb5b1c" />

- **Presentation:** MRI 업로드, 조영 비교, Mask 오버레이, 차트 시각화, 다운로드
- **Application:** `Flask`, `shutil`, `pathlib`
- **Model:** `NIfTI Pipeline` → 분할(`Encoder-Decoder`, `Skip Connection`) → 조영 생성(`Conditional GAN`, `PatchGAN`)
- **Libraries & Infra:** `React`, `Tailwind CSS`, `shadcn/ui`, `PyTorch`, `NumPy`, `PIL`, `nibabel`, `Python`, `CUDA`, `GPU`, `Window`

---

## 👤 Use Cases
<img width="1660" height="911" alt="9" src="https://github.com/user-attachments/assets/ad614cea-d539-4ac4-869d-bf4efb91c50e" />

- **사용자:** MRI 업로드, 결과 확인, 이미지 저장, 그래프 시각화
- **시스템:** Flask 수신 → 조영 이미지 생성 → `<<include>>` 결과 반환 → `<<include>>` 결과 시각화

---

## 📊 Performance

### 1. 영상 품질
| 지표 | 값 | 기준 |
| --- | --- | --- |
| **LPIPS** | `0.1028` | ↓ |
| **MAE** | `0.0352` | ↓ |
| **MS-SSIM** | `0.5602` | ↑ |
| **MSE** | `0.0073` | ↓ |

### 2. 크기별 종양 탐지
| 구분 | 크기 | 정확도 | 정답 / 전체 |
| --- | --- | --- | --- |
| **Normal** | - | `96.0%` | `786 / 819` |
| **Tumor** | All | `38.8%` | `299 / 771` |
| **Tumor** | `≥ 200 px` | **`79.5%`** | `253 / 364` |
| **Tumor** | `≥ 400 px` | **`78.3%`** | `119 / 152` |

### 3. 슬라이스 분류 (실제조영 학습)
| 지표 | 비조영 MRI | 예측 조영 MRI | 변화 |
| --- | --- | --- | --- |
| **Accuracy** | `0.6346` | **`0.6830`** | +0.0484 |
| **F1-score** | `0.5333` | **`0.5731`** | +0.0398 |
| **AUROC** | `0.7534` | **`0.7564`** | +0.0030 |
| **Sensitivity** | `0.6874` | **`0.7226`** | +0.0352 |
| **Specificity** | `0.6116` | **`0.6513`** | +0.0397 |

---

## 🖼️ UI & Visualization
<img width="8452" height="1949" alt="그림8" src="https://github.com/user-attachments/assets/f64b40dc-6537-48e4-b08c-d04036212363" />

- 원본·가상 조영 MRI 나란히 비교 및 병변·결과 시각화

---

## 💡 Contribution

- **PM:** `PM_WBS.md`, `CM_checklist.md`, `QA_checklist.md` 기반 일정·형상·품질 관리
- **UI / 시각화:** `index.html` 기반 결과 비교 뷰어 및 화면 구성, 모델·서버 출력 시각화 연계

---

## 📂 Structure

```text
V-MAP/
├── README.md
├── VCE.ipynb
├── server.py
├── index.html
├── PM_WBS.md
├── CM_checklist.md
└── QA_checklist.md
