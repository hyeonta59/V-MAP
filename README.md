# 🧠 조영증강 뇌종양 MRI 변환 시스템 (V-MAP)

비조영 뇌종양 MRI를 기반으로 가상 조영증강 MRI 영상을 생성하고, 병변 영역 확인 및 결과 비교·시각화를 지원하는 웹 기반 시스템입니다.

---

## 📌 Project Overview
<img width="1625" height="1152" alt="2" src="https://github.com/user-attachments/assets/d3b9f302-041e-4a9a-b3c4-768262e164bb" />


조영증강 뇌종양 MRI는 종양의 경계와 범위를 파악하고 치료 계획을 세우는 데 핵심적이지만, 조영제 투여에 따른 부작용·알레르기 위험, 신장 기능 부담, 검사 비용 및 시간 증가 등의 한계가 존재합니다. **V-MAP**은 비조영 MRI 입력으로부터 조영증강 MRI 변환 결과를 생성하고, 원본과 생성 결과를 비교·시각화하여 의료진 및 검토자의 판단을 보조할 수 있도록 설계되었습니다.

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
비조영 뇌종양 MRI 입력부터 전처리, 종양 영역 세그멘테이션, 가상 조영증강 MRI 생성, 서버 연동 및 브라우저 시각화까지 하나의 파이프라인으로 연결했습니다.

> 💡 통합 파이프라인 다이어그램 이미지를 추가할 경우 `assets/pipeline.png` 경로에 업로드한 뒤 아래 주석을 해제해 주세요.
> `![End-to-End Pipeline](assets/pipeline.png)`

```text
[비조영 뇌종양 MRI 입력]
        │
        ▼
[영상 전처리 (CLAHE 등)]
        │
        ▼
[병변 세그멘테이션 (U-Net)]
        │
        ▼
[가상 조영증강 MRI 생성 (Pix2pixGAN)]
        │
        ▼
[서버 연동 및 결과 처리 (server.py)]
        │
        ▼
[웹 결과 비교 및 시각화 (index.html)]
