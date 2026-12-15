# 🧠 조영증강 뇌종양 MRI 변환 시스템 (V-MAP)

비조영 뇌종양 MRI를 기반으로 가상 조영증강 MRI 영상을 생성하고, 병변 영역 확인 및 결과 비교·시각화를 지원하는 웹 기반 시스템입니다.

---

## 📌 Project Overview
<img width="1613" height="1152" alt="4" src="https://github.com/user-attachments/assets/6623cf78-e620-400e-91fa-cbe2897d79ad" />


조영증강 뇌종양 MRI는 종양 경계 파악에 중요하지만 조영제 부작용·비용 등의 한계가 있습니다. V-MAP은 비조영 MRI로 가상 조영 영상을 생성·비교해 진단 검토를 돕는 시스템입니다.

---

| 항목 | 내용 |
| --- | --- |
| **프로젝트명** | 조영증강 뇌종양 MRI 변환 시스템 (V-MAP) |
| **수행 조직** | MediCore (2026년 1학기 융합캡스톤디자인 I) |
| **개발 기간** | 2026.03 – 2026.06 |
| **담당 역할** | PM, MRI 생성 결과 시각화 및 비교 기능 구현, UI 설계·개발 |
| **주요 모델** | U-Net (세그멘테이션), Pix2pixGAN (조영증강 영상 변환) |

---

## 🛠️ Tech Stack & Environment

| 구분 | 항목 |
| --- | --- |
| **개발 언어** | Python, Java, HTML |
| **개발 Tool** | Google Colab, Jupyter Notebook |
| **실행 환경** | Web Browser (Chrome, Edge) |
| **주요 활용 기술** | PyTorch, CLAHE 전처리, U-Net, Pix2pixGAN, 웹 기반 결과 비교 뷰어 |

---

## 🔄 End-to-End Pipeline & Flowchart

### 1. 통합 파이프라인
<img width="4344" height="1971" alt="1" src="https://github.com/user-attachments/assets/d2711373-b04f-4804-bfaf-739c62e5c580" />

비조영 뇌종양 MRI(`Pre`)에서 **U-Net**으로 병변 마스크(`Pred Mask`)를 추출한 뒤, 이를 결합해 가상 조영 MRI(`Pred_Post`)를 생성하는 2단계 파이프라인입니다. **Global/Local PatchGAN**과 종양 주변 **Ring ROI** 기반 손실로 전체 영상 품질과 병변 경계 표현을 함께 학습합니다.

- **1단계 세그멘테이션 (U-Net):** 비조영 입력(`Pre`)으로부터 종양 영역 마스크(`Pred Mask`) 추출
- **2단계 조영 변환 (Generator):** 비조영 영상(`Pre`)과 예측 마스크(`Pred Mask`)를 입력받아 가상 조영 영상(`Pred_Post`) 생성
- **판별 및 손실 반영:** 전체 영상을 보는 **Global PatchGAN**, 종양 마스크 확장 및 **Ring ROI**를 보는 **Local PatchGAN**을 적용하고, **Adversarial Loss(Global, Local)**와 **Reconstruction Loss(Weighted L1)**를 결합해 `L_G_total`로 최적화

---

### 2. 처리 흐름도 (Flowchart)
1. 비조영 뇌종양 MRI 입력
2. 영상 전처리 및 U-Net 기반 병변 세그멘테이션
3. Pix2pixGAN 기반 가상 조영증강 MRI 생성
4. `server.py` 결과 전달 및 `index.html` 원본·생성 영상 비교 렌더링

---

## 🏗️ System Architecture

**Presentation Layer**, **Application Layer**, **Model Layer**를 중심으로 **LIBRARIES**와 **INFRA**가 연계된 계층형 시스템 아키텍처입니다. 입력된 MRI를 전처리·분할·조영 변환 모델로 처리하고, 결과를 웹 화면에서 비교·시각화 및 다운로드할 수 있도록 구성했습니다.

- **Presentation Layer (전체 개발):** MRI 이미지 업로드, 분석 결과 파일 다운로드, 조영 MRI 비교, Mask 오버레이, 차트 시각화
- **Application Layer (일부 개발 / 재사용):** `Flask` 서버 연동 및 `shutil`, `pathlib` 기반 파일·경로 처리
- **Model Layer (일부 개발):**
  - **종양 탐지 및 분할 모델:** `Encoder-Decoder`, `Skip Connection`
  - **조영 이미지 생성 모델:** `Conditional GAN`, `PatchGAN Discriminator`
  - **이미지 전처리:** `NIfTI Pipeline`
- **LIBRARIES (재사용):**
  - **UI LIBRARIES:** `React`, `shadcn/ui`, `Tailwind CSS`
  - **MODEL LIBRARIES:** `PyTorch`, `torchvision`, `Numpy`, `PIL`, `nibabel`, `tqdm`
- **INFRA (재사용):** `Python`, `CUDA`, `GPU`, `Window`
- 
---

## 👤 Use Cases

| ID | 유스케이스 | 주요 흐름 | 기대 결과 |
| --- | --- | --- | --- |
| **UC-01** | 비조영 MRI 입력 및 변환 요청 | 비조영 MRI 입력 후 변환 실행 | 전처리 → 세그멘테이션 → 조영 변환 수행 |
| **UC-02** | 원본·변환 MRI 비교 조회 | 생성된 가상 조영 MRI 조회 | 비조영 원본과 예측 조영 영상 비교 확인 |
| **UC-03** | 병변 영역 및 분석 결과 확인 | 종양 영역 및 지표 확인 | 병변 위치·범위 및 관련 결과 검토 |
| **UC-04** | 결과 확인 및 산출물 점검 | 결과 검토 및 관리 문서 확인 | 검토 결과 확보 및 일정·형상·품질 기준 점검 |

---

## 📊 Model Performance

| 평가 구분 | 지표 / 내용 | 비고 |
| --- | --- | --- |
| **종양 탐지 성능** | 예측 조영 영상 기준 200px 이상 종양 약 78~80% 탐지 정확도 | 비조영 기반 가상 조영 MRI 검증 결과 |
| **파이프라인 구성** | U-Net 세그멘테이션 + Pix2pixGAN 조영증강 변환 | 병변 경계 및 조영 패턴 반영 |

---

## 🖼️ UI & Result Visualization

- **비교 뷰어:** 비조영 입력 영상과 생성된 조영증강 MRI를 나란히 배치해 변화와 경계를 비교
- **결과 시각화:** 병변 영역 확인 및 검토가 직관적으로 이루어지도록 화면 구성

---

## 💡 My Contribution

- **PM 및 일정·품질 관리:** `PM_WBS.md`, `CM_checklist.md`, `QA_checklist.md` 기반 일정·형상·품질 관리
- **UI 설계 및 화면 구현:** `index.html` 중심 결과 비교 및 시각화 화면 구성
- **결과 연계 및 시각화:** 모델·서버 출력이 웹 화면에서 명확히 보이도록 시각화 정리

---

## 📂 Repository Structure

```text
V-MAP/
├── README.md
├── VCE.ipynb
├── server.py
├── index.html
├── PM_WBS.md
├── CM_checklist.md
└── QA_checklist.md
