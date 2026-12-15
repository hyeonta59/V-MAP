# 조영증강 뇌종양 MRI 변환 시스템 (V-MAP)

> 비조영 MRI를 기반으로 조영증강 뇌종양 MRI 영상을 생성하고 결과를 시각화·비교하는 시스템

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)

---

## 📌 Project Overview

조영증강 뇌종양 MRI는 종양 진단과 치료 계획에 중요하지만, 조영제 사용에 따른 비용과 환자 부담·위험 요소가 존재합니다. 본 프로젝트는 비조영 MRI 입력을 바탕으로 조영증강 MRI 영상을 생성하고, 생성 결과를 확인·비교할 수 있도록 구성한 시스템입니다.

| 항목 | 내용 |
| --- | --- |
| **프로젝트명** | 조영증강 뇌종양 MRI 변환 시스템 (V-MAP) |
| **개발 기간** | 2026.03 – 2026.06 |
| **담당 역할** | PM, MRI 생성 결과 시각화 및 비교 기능 구현, UI 설계·개발 |
| **주요 스택** | Python, PyTorch, HTML, Jupyter Notebook |

---

## 🏗️ System Architecture & Flow

### 1. 시스템 아키텍처
<!-- 넣으면 좋은 사진: 웹 UI(index.html), 서버(server.py), 모델/실험(VCE.ipynb) 간 구성 및 데이터 흐름을 나타낸 아키텍처 다이어그램 -->
<!-- ![V-MAP 시스템 아키텍처](readme_assets/architecture.png) -->

### 2. 처리 흐름도
<!-- 넣으면 좋은 사진: 비조영 MRI 입력 -> 종양 분할 및 조영증강 생성 -> 비교·시각화 출력까지의 단계별 흐름도 -->
<!-- ![V-MAP 처리 흐름도](readme_assets/workflow.png) -->

---

## 🖼️ UI & Result Visualization

<!-- 넣으면 좋은 사진: 웹 화면(index.html) 또는 입력 영상과 조영증강 생성 결과를 나란히 비교·시각화한 화면 캡처 (비식별 샘플 기준) -->
<!-- ![V-MAP 결과 비교 화면](readme_assets/ui-comparison.png) -->

---

## 💡 My Contribution

- **PM 및 일정·품질 관리:** `PM_WBS.md`, `CM_checklist.md`, `QA_checklist.md` 등 프로젝트 진행 일정과 체크리스트 관리에 참여했습니다.
- **UI 설계 및 화면 구성:** `index.html`을 중심으로 결과를 확인하고 비교하기 쉬운 화면 구조를 설계·구현했습니다.
- **결과 시각화 및 연계:** 모델 실험 및 서버·화면 연동 과정에서 생성 결과 비교와 시각화가 직관적으로 보이도록 구성했습니다.

---

## 📂 Repository Files

| 파일명 | 설명 |
| --- | --- |
| `VCE.ipynb` | 영상 생성 및 실험 노트북 |
| `server.py` | 요청 처리 및 연동용 Python 서버 스크립트 |
| `index.html` | 결과 확인 및 비교를 위한 웹 인터페이스 |
| `PM_WBS.md` | 프로젝트 일정(WBS) 관리 문서 |
| `CM_checklist.md` | 형상 관리 체크리스트 |
| `QA_checklist.md` | 품질 검증 체크리스트 |
| `README.md` | 프로젝트 소개 및 문서 |

---

## 🚀 Quick Start

```bash
# 1. 저장소 클론
git clone [https://github.com/hyeonta59/V-MAP.git](https://github.com/hyeonta59/V-MAP.git)
cd V-MAP

# 2. 서버 실행 (환경 및 의존성 설정 후)
python server.py
