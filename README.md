# 🧠 조영증강 뇌종양 MRI 변환 시스템 (V-MAP)

## 📌 Project Overview
<img width="1613" height="1152" alt="4" src="[https://github.com/user-attachments/assets/6623cf78-e620-400e-91fa-cbe2897d79ad](https://github.com/user-attachments/assets/6623cf78-e620-400e-91fa-cbe2897d79ad)" />

비조영 뇌종양 MRI를 기반으로 가상 조영증강 MRI 영상을 생성하고, 병변 영역 확인 및 결과 비교·시각화를 지원하는 웹 기반 시스템입니다.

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
<img width="4344" height="1971" alt="1" src="[https://github.com/user-attachments/assets/d2711373-b04f-4804-bfaf-739c62e5c580](https://github.com/user-attachments/assets/d2711373-b04f-4804-bfaf-739c62e5c580)" />

비조영 MRI(`Pre`)로 병변 마스크(`Pred Mask`)를 뽑고, 이를 합쳐 가상 조영 MRI(`Pred_Post`)를 만드는 2단계 구조입니다. 전체 영상 자연스러움과 종양 경계 디테일을 동시에 잡도록 설계했습니다.

- **1단계 (마스크 추출):** 비조영 MRI(`Pre`) → **U-Net** → 종양 마스크(`Pred Mask`)
- **2단계 (가상 조영 생성):** `Pre` + `Pred Mask` → **Generator** → 가상 조영 MRI(`Pred_Post`)
- **학습 보완:** 전체를 보는 **Global PatchGAN**과 종양 주변(`Ring ROI`)을 보는 **Local PatchGAN**, 복원 손실(`Weighted L1`)을 함께 반영해 `L_G_total`로 학습

---

### 2. 처리 흐름도 (Flowchart)
<img width="1095" height="744" alt="그림6" src="[https://github.com/user-attachments/assets/023a7bc9-edb7-4b5e-9c33-ac1db59ade39](https://github.com/user-attachments/assets/023a7bc9-edb7-4b5e-9c33-ac1db59ade39)" />

**UI**에서 MRI 폴더 업로드 및 분석 요청을 보내면, **서버**를 거쳐 **모델**이 전처리·분할·조영 변환을 수행하고 결과를 다시 **UI** 시각화 화면으로 보여주는 흐름입니다.

- **UI:** 프로그램 실행 → 환자 정보 입력 및 MRI 이미지 폴더 업로드 → 분석 수행 및 결과 생성 → 시각화 화면 제공
- **서버 연동:** UI에서 `서버에 모델 요청` 전달 및 `Python 서버에서 모델 로딩`
- **모델 처리:** 비조영 MRI 이미지 → `CLAHE 기반 전처리` → 종양 탐지 및 분할 모델(`U-Net`) → `MASK 이미지 생성` → 조영 이미지 생성 모델(`Pix2PixGAN`) → 조영 MRI 이미지 생성

---

## 🏗️ System Architecture
<img width="1263" height="1073" alt="3" src="[https://github.com/user-attachments/assets/df7b91ba-f832-4dd0-a606-0d20f8394987](https://github.com/user-attachments/assets/df7b91ba-f832-4dd0-a606-0d20f8394987)" />

MRI 업로드부터 모델 추론, 웹 비교·시각화까지 이어지는 3계층(Presentation · Application · Model)과 라이브러리·인프라 구조입니다.

- **Presentation:** MRI 업로드, 조영 비교, Mask 오버레이, 차트 시각화, 결과 다운로드
- **Application:** `Flask` 서버 및 `shutil`·`pathlib` 파일 처리
- **Model:** `NIfTI Pipeline` 전처리 → 분할(`Encoder-Decoder`, `Skip Connection`) → 조영 생성(`Conditional GAN`, `PatchGAN`)
- **Libraries & Infra:** `React`·`Tailwind CSS`·`shadcn/ui`, `PyTorch`·`NumPy`·`PIL`·`nibabel`, `Python`·`CUDA`·`GPU`·`Window`

---

## 👤 Use Cases
<img width="1660" height="911" alt="9" src="[https://github.com/user-attachments/assets/8c46681f-0cd5-4303-8f49-dc796f6078c0](https://github.com/user-attachments/assets/8c46681f-0cd5-4303-8f49-dc796f6078c0)" />

**사용자**와 **AI 조영 적용 변환 시스템** 간 주요 기능 흐름과 포함(`<<include>>`) 관계입니다.

- **사용자:** MRI 파일 업로드, 변환 결과 확인, 변환 이미지 저장, 결과 그래프 시각화
- **시스템 처리:** Flask 서버 수신 → 가상 조영 이미지 생성 → `<<include>>` 생성 결과 반환 → `<<include>>` 생성 결과 시각화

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
