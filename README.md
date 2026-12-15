<img width="1263" height="1073" alt="3" src="https://github.com/user-attachments/assets/f4e8e48e-3a64-419a-8312-218e3fb08aff" /># 🧠 조영증강 뇌종양 MRI 변환 시스템 (V-MAP)

비조영 뇌종양 MRI를 기반으로 가상 조영증강 MRI 영상을 생성하고, 병변 영역 확인 및 결과 비교·시각화를 지원하는 웹 기반 시스템입니다.

---

## 📌 Project Overview
<img width="1613" height="1152" alt="4" src="https://github.com/user-attachments/assets/6623cf78-e620-400e-91fa-cbe2897d79ad" />


조영증강 뇌종양 MRI는 종양 경계 파악에 중요하지만 조영제 부작용·비용 등의 한계가 있습니다. V-MAP은 비조영 MRI로 가상 조영 영상을 생성·비교해 진단 검토를 돕는 시스템입니다.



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

비조영 MRI(`Pre`)로 병변 마스크(`Pred Mask`)를 뽑고, 이를 합쳐 가상 조영 MRI(`Pred_Post`)를 만드는 2단계 구조입니다. 전체 영상 자연스러움과 종양 경계 디테일을 동시에 잡도록 설계했습니다.

- **1단계 (마스크 추출):** 비조영 MRI(`Pre`) → **U-Net** → 종양 마스크(`Pred Mask`)
- **2단계 (가상 조영 생성):** `Pre` + `Pred Mask` → **Generator** → 가상 조영 MRI(`Pred_Post`)
- **학습 보완:** 전체를 보는 **Global PatchGAN**과 종양 주변(`Ring ROI`)을 보는 **Local PatchGAN**, 복원 손실(`Weighted L1`)을 함께 반영해 `L_G_total`로 학습

---

### 2. 처리 흐름도 (Flowchart)
1. 비조영 뇌종양 MRI 입력
2. 영상 전처리 및 U-Net 기반 병변 세그멘테이션
3. Pix2pixGAN 기반 가상 조영증강 MRI 생성
4. `server.py` 결과 전달 및 `index.html` 원본·생성 영상 비교 렌더링

---
## 🏗️ System Architecture

<img width="1263" height="1073" alt="3" src="https://github.com/user-attachments/assets/df7b91ba-f832-4dd0-a606-0d20f8394987" />

MRI 업로드부터 모델 추론, 웹 비교·시각화까지 이어지는 3계층(Presentation · Application · Model)과 라이브러리·인프라 구조입니다.

- **Presentation:** MRI 업로드, 조영 비교, Mask 오버레이, 차트 시각화, 결과 다운로드
- **Application:** `Flask` 서버 및 `shutil`·`pathlib` 파일 처리
- **Model:** `NIfTI Pipeline` 전처리 → 분할(`Encoder-Decoder`, `Skip Connection`) → 조영 생성(`Conditional GAN`, `PatchGAN`)
- **Libraries & Infra:** `React`·`Tailwind CSS`·`shadcn/ui`, `PyTorch`·`NumPy`·`PIL`·`nibabel`, `Python`·`CUDA`·`GPU`·`Window`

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
