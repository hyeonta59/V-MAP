# 🧠 V-MAP

## 📌 Overview

비조영 뇌종양 MRI를 기반으로 가상 조영증강 MRI 영상을 생성하고, 병변 영역 확인 및 결과 비교·시각화를 지원하는 웹 기반 시스템입니다.


<img width="1613" height="1152" alt="4" src="https://github.com/user-attachments/assets/ab1f7020-2ecb-4255-b8b9-49d8075a00a6" />

- **수행 조직:** MediCore (2026년 1학기 융합캡스톤디자인 I)
- **개발 기간:** 2026.03 – 2026.06
- **담당 역할:** PM, MRI 생성 결과 시각화 및 비교 기능 구현, UI 설계·개발
- **주요 모델:** U-Net (세그멘테이션), Pix2pixGAN (조영증강 영상 변환)

---

## 🛠️ Tech Stack

| 구분 | 항목 |
| --- | --- |
| **개발 언어** | Python, Java, HTML |
| **개발 Tool** | Google Colab, Jupyter Notebook |
| **실행 환경** | Web Browser (Chrome, Edge) |
| **주요 활용 기술** | PyTorch, CLAHE 전처리, U-Net, Pix2pixGAN, 웹 기반 결과 비교 뷰어 |

---

## 🔄 Pipeline & Flow

### 1. Pipeline
<img width="4344" height="1971" alt="1" src="https://github.com/user-attachments/assets/410fda0a-222e-415e-8a4a-0f2a694f517c" />

비조영 MRI(`Pre`)로 병변 마스크(`Pred Mask`)를 뽑고, 이를 합쳐 가상 조영 MRI(`Pred_Post`)를 만드는 2단계 구조입니다. 전체 영상 자연스러움과 종양 경계 디테일을 동시에 잡도록 설계했습니다.

- **1단계 (마스크 추출):** 비조영 MRI(`Pre`) → **U-Net** → 종양 마스크(`Pred Mask`)
- **2단계 (가상 조영 생성):** `Pre` + `Pred Mask` → **Generator** → 가상 조영 MRI(`Pred_Post`)
- **학습 보완:** 전체를 보는 **Global PatchGAN**과 종양 주변(`Ring ROI`)을 보는 **Local PatchGAN**, 복원 손실(`Weighted L1`)을 함께 반영해 `L_G_total`로 학습

---

### 2. Flowchart

<img width="1095" height="744" alt="그림6" src="https://github.com/user-attachments/assets/d2391ecd-6453-4712-ab10-5c2bf0f77794" />

**UI**에서 MRI 폴더 업로드 및 분석 요청을 보내면, **서버**를 거쳐 **모델**이 전처리·분할·조영 변환을 수행하고 결과를 다시 **UI** 시각화 화면으로 보여주는 흐름입니다.

- **UI:** 프로그램 실행 → 환자 정보 입력 및 MRI 이미지 폴더 업로드 → 분석 수행 및 결과 생성 → 시각화 화면 제공
- **서버 연동:** UI에서 `서버에 모델 요청` 전달 및 `Python 서버에서 모델 로딩`
- **모델 처리:** 비조영 MRI 이미지 → `CLAHE 기반 전처리` → 종양 탐지 및 분할 모델(`U-Net`) → `MASK 이미지 생성` → 조영 이미지 생성 모델(`Pix2PixGAN`) → 조영 MRI 이미지 생성

---

## 🏗️ Architecture
<img width="1263" height="1073" alt="3" src="https://github.com/user-attachments/assets/612a3679-3ced-4805-80f7-1ba9f0cb5b1c" />

MRI 업로드부터 모델 추론, 웹 비교·시각화까지 이어지는 3계층(Presentation · Application · Model)과 라이브러리·인프라 구조입니다.

- **Presentation:** MRI 업로드, 조영 비교, Mask 오버레이, 차트 시각화, 다운로드
- **Application:** `Flask` 서버 및 `shutil`·`pathlib` 파일 처리
- **Model:** `NIfTI Pipeline` 전처리 → 분할(`Encoder-Decoder`, `Skip Connection`) → 조영 생성(`Conditional GAN`, `PatchGAN`)
- **Libraries & Infra:** `React`·`Tailwind CSS`·`shadcn/ui`, `PyTorch`·`NumPy`·`PIL`·`nibabel`, `Python`·`CUDA`·`GPU`·`Window`

---

## 👤 Use Cases
<img width="1660" height="911" alt="9" src="https://github.com/user-attachments/assets/ad614cea-d539-4ac4-869d-bf4efb91c50e" />

**사용자**와 **AI 조영 적용 변환 시스템** 간 주요 기능 흐름과 포함(`<<include>>`) 관계입니다.

- **사용자:** MRI 파일 업로드, 변환 결과 확인, 변환 이미지 저장, 결과 그래프 시각화
- **시스템 처리:** Flask 서버 수신 → 가상 조영 이미지 생성 → `<<include>>` 생성 결과 반환 → `<<include>>` 생성 결과 시각화

---

## 📊 Performance

### 1. 영상 품질 평가
| 지표 | 수치 | 방향 | 비고 |
| --- | --- | --- | --- |
| **LPIPS** | `0.1028` | 낮을수록 좋음 (↓) | 지각적 유사도 |
| **MAE** | `0.0352` | 낮을수록 좋음 (↓) | 평균 절대 오차 |
| **MS-SSIM** | `0.5602` | 높을수록 좋음 (↑) | 다중 스케일 구조 유사도 |
| **MSE** | `0.0073` | 낮을수록 좋음 (↓) | 평균 제곱 오차 |

### 2. 크기별 종양 탐지 성능
| Class | Tumor Size | Accuracy | Correct / Total | 비고 |
| --- | --- | --- | --- | --- |
| **Normal** | - | `96.0%` | `786 / 819` | 정상 기준 |
| **Tumor** | All | `38.8%` | `299 / 771` | 전체 종양 |
| **Tumor** | `≥ 200 px` | **`79.5%`** | `253 / 364` | 200px 이상 약 78~80% 수준 |
| **Tumor** | `≥ 400 px` | **`78.3%`** | `119 / 152` | 400px 이상 종양 |

### 3. 슬라이스 분류 테스트 결과
| 지표 | 비조영 MRI | 예측 조영 MRI | 변화 |
| --- | --- | --- | --- |
| **Accuracy** | `0.6346` | **`0.6830`** | +0.0484 |
| **F1-score** | `0.5333` | **`0.5731`** | +0.0398 |
| **AUROC** | `0.7534` | **`0.7564`** | +0.0030 |
| **Sensitivity** | `0.6874` | **`0.7226`** | +0.0352 |
| **Specificity** | `0.6116` | **`0.6513`** | +0.0397 |

---

## 🖼️ UI & Visualization
<img width="8474" height="1971" alt="그림9" src="https://github.com/user-attachments/assets/d227a0dc-afcb-496c-92f1-7a305dd496f2" />

- **비교 뷰어:** 비조영 입력 영상과 생성된 조영증강 MRI를 나란히 배치해 변화와 경계를 비교
- **결과 시각화:** 병변 영역 확인 및 검토가 직관적으로 이루어지도록 화면 구성

---

## 💡 Contribution

프로젝트 총괄(**PM**)과 **결과 비교·시각화 및 UI 구현**을 맡아, 모델 추론 결과가 실제 화면에서 직관적으로 비교·검토되도록 구성했습니다.

- **프로젝트 총괄 및 일정·형상·품질 관리 (PM):** `PM_WBS.md`, `CM_checklist.md`, `QA_checklist.md`를 기반으로 팀 일정 조율, 산출물 형상 관리, 품질 검증 기준 점검 수행
- **UI 설계 및 화면 구현:** `index.html`을 중심으로 MRI 입력부터 조영 비교·시각화까지 이어지는 화면 구조 설계 및 인터랙션 구현
- **추론 결과 연계 및 시각화:** 서버(`server.py`) 및 모델(`VCE.ipynb`) 출력과 연계해 원본·가상 조영 MRI 비교 및 병변·결과 시각화가 명확히 드러나도록 구성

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
