<div align="center">

# Garam Park · 박가람

**AI Product & Platform Developer**

AI 기술을 실제 제품과 서비스로 연결하는 개발자입니다.  
LLM 플랫폼, 실시간 AI 추론, 웹서비스 기획·개발·배포를 경험하고 있습니다.

동국대학교 컴퓨터AI학부 · MonoFlow · MEVI

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/p-garam/)
[![CampusScanner](https://img.shields.io/badge/CampusScanner-Live-334155?style=flat-square)](https://campusscanner.com/)
[![SOVIS](https://img.shields.io/badge/SOVIS-Project-334155?style=flat-square)](https://sovis-team.github.io/)
[![MEVI](https://img.shields.io/badge/MEVI-Team-334155?style=flat-square)](https://mevi-team.github.io/)

**한국어** · [English](README.en.md)

</div>

---

## Experience

| 소속 | 역할 | 기간 |
| :--- | :--- | :--- |
| **MonoFlow (모노플로우)** | AI 서비스·플랫폼 개발 / 현장실습 | 2026.09 – 현재 |
| **[MEVI](https://mevi-team.github.io/)** | 공동대표 · 공동 개발자 | 2026 – 현재 |

### MonoFlow — AI 서비스 및 플랫폼 개발

기업·공공기관용 생성형 AI 서비스의 품질 개선과 멀티 LLM API 플랫폼 개발을 담당합니다.

- **MonoRouter:** 단일 OpenAI 호환 API로 여러 AI 모델을 이용하는 플랫폼. 모델·Provider 라우팅, API Key 인증, 사용량·과금, 결제 및 운영 콘솔 개발. AWS 배포 및 내부 테스트 진행.
- **MonoGPT:** 이미지 생성 실패 사례 분석, 모델 호출 전 입력 전처리 알고리즘 개발, 서비스 QA 및 품질 개선.
- B2B 고객 미팅, 제품 시연 및 AI 서비스 활용 교육 참여.
- 현장실습 이후 학업과 병행하는 근무 연장 제의 수령.

[MonoGPT 서비스](https://monogpt.kr/) · [제품 소개](https://monogpt.kr/about) · [MonoRouter 도움말](https://monogpt.kr/support/kr/collections/monorouter)

## Awards

| 수상 | 대회 | 프로젝트 |
| :--- | :--- | :--- |
| **은상** | 2026 달서 전국 대학생 AI활용 아이디어 콘테스트 | [SoundVisualizer](https://sovis-team.github.io/) |
| **장려상** | 제13회 전국 ICT융합 공모전 | [SoundVisualizer](https://sovis-team.github.io/) |
| **입선** | 한국장애인재단 2026 장애인 분야 해커톤 · 디지털 포용 | [SoundVisualizer](https://sovis-team.github.io/) |

## Featured Projects

### 01 · SoundVisualizer — SOVIS

청각장애인·난청인이 게임과 일상에서 소리의 방향·세기·종류를 실시간으로 인지할 수 있는 Windows·Android 접근성 소프트웨어입니다.

**Role:** AI Inference Engineer · Windows / Android AI 담당

- 16kHz mono 및 log-mel 입력 전처리, 학습 데이터 정제·정규화.
- YAMNet ONNX 521개 클래스의 3개 범주 매핑, 전이학습 실험 및 Gunshot Booster 결합.
- Top-k, confidence threshold, 게이팅·폴백 및 프레임 안정화로 오탐과 짧은 위협음 미탐 개선.
- Android Qualcomm YAMNet 전처리, Silero VAD 음성 조기 감지 및 AI 평가 도구 개발.

**제품 및 대외 성과**

- Windows: Microsoft Store · Chocolatey · GitHub / Android: 원스토어 · GitHub 출시.
- 18개 언어 지원, 공모전 수상·입선 3건.
- 국립서울농학교 실증 3차례, Android 실증 참여자 6명 중 5명 사용 의향.
- 서울시 수어통역센터 부장 미팅 및 피드백, 중구 수어통역센터 미팅 및 행사 소개 예정.
- 게임조선 보도, HearingTracker 및 AlternativeTo 소개.

`Python` `YAMNet` `ONNX Runtime` `Audio Processing` `Silero VAD`

[공식 홈페이지](https://sovis-team.github.io/) · [Windows GitHub](https://github.com/SOVIS-Team/SoundVisualizer-Windows) · [Android GitHub](https://github.com/SOVIS-Team/SoundVisualizer-Android)  
[Microsoft Store](https://apps.microsoft.com/detail/9ngh48vcrfw2) · [원스토어](https://m.onestore.co.kr/v2/ko-kr/app/0001013096) · [게임조선 기사](https://www.gamechosun.co.kr/webzine/article/view.php?bid=11&from=articlelist&no=227860) · [HearingTracker](https://www.hearingtracker.com/apps/sound-alerts) · [AlternativeTo](https://alternativeto.net/software/soundvisualizer/about/)

### 02 · MARC 2026 — Multi-Camera Vision-Language Grounding

IEEE MetaCom 2026 연계 Meta-Sejong AI Robotics Challenge. 자연어로 주어진 목표 물체와 랜드마크의 관계를 이해하고 다중 카메라 영상에서 목표의 3D 좌표를 추정하는 시스템입니다.

**Role:** 5인 팀장 · AI System & Submission Lead

- YOLOE 다중 카메라 탐지와 MobileCLIP2 장면 평가를 결합한 정밀 탐지 구조 설계.
- 탐지 근거 보존, 공간 관계 재검증, 3D 좌표 추정 및 불확실한 응답 보류 구조 적용.
- 실험 전략, 회귀 평가, 시스템 통합, 논문 원고 및 Stage 1 예선 제출 주도.

`Python` `ROS 2` `YOLOE` `MobileCLIP2` `Docker` `3D Geometry`

### 03 · CampusScanner — MEVI

한국 대학생을 위한 해외 대학 Summer·Winter School 탐색·비교 플랫폼입니다. Grenoble INP 참가 경험에서 출발해 최초 기획하고 공동 개발했습니다.

**Role:** 공동대표 · Product & Full-stack Developer

- 국가·시즌·연도별 탐색, 일정·참가비·마감일 비교, 북마크 및 사용자 기능 개발.
- 대학 공식 웹·PDF 기반 데이터 수집·정규화, 출처 관리, 검수·공개 및 변경 감지 파이프라인 구축.
- UI/UX, 배포·운영, 마케팅 기획까지 공동 참여. **2026.11.27 공개 베타 출시.**

`Next.js` `React` `TypeScript` `Python` `Supabase` `PostgreSQL` `Render`

[Live Service](https://campusscanner.com/) · [MEVI 홈페이지](https://mevi-team.github.io/) · [GitHub Organization](https://github.com/MEVI-TEAM)

### Other Projects

| 프로젝트 | 소개 및 개인 기여 | 기술 |
| :--- | :--- | :--- |
| **TravelBirdy** | 한국장학재단 사회리더 대학생 멘토링 팀 프로젝트. 국내 여행 일정 추천 서비스의 AI·데이터 파트장으로 관광지 데이터 정규화, Gemini 추천 로직, 응답 검증 및 Spring Boot Callback 연동 구현 | `Python` `FastAPI` `Gemini` `Pydantic` |
| **[여행 한 편](https://my-travel-app-zeta.vercel.app/)** | AI 맞춤형 여행 시나리오 생성 웹서비스. 1인 기획·개발·배포, OAuth, 이용권, 보관함, PDF 생성 및 응답 정규화 구현. [GitHub](https://github.com/P-garam/my-travel-app) | `React` `TypeScript` `Supabase` `Gemini` |
| **[BDA 전력 소비 예측](https://github.com/P-garam/BDA-power-consumption-analysis)** | 스마트 팩토리 13개 설비의 전력 소비 분석 및 예측. 시계열 전처리, Prophet + XGBoost 하이브리드 모델 구현, MAE 89.67W · SMAPE 0.23% (검증 데이터) | `Python` `pandas` `Prophet` `XGBoost` |

## Education & Activities

| 활동 | 내용 |
| :--- | :--- |
| **동국대학교 컴퓨터AI학부** | 2024.03 – 현재 |
| **Grenoble INP – Ensimag, France** | 2025.06–07 MIAI Summer School in Artificial Intelligence. 3 ECTS, 국내 전공 영어강의 2학점 인정 및 교내 장학금 수혜. [AI & Health 실습](https://github.com/P-garam/Healthcare-ML-Grenoble_Summer_Program) |
| **수학 학원 조교** | 7개월 근무, 학생 질의응답·풀이 설명·채점·운영 지원 및 강사 전환 제안 |

## Certifications

`ADsP` · `SQLD` · `AWS Certified AI Practitioner`

## Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-475569?style=flat-square)

**AI / ML**

![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![LLM APIs](https://img.shields.io/badge/LLM_APIs-334155?style=flat-square)
![YAMNet](https://img.shields.io/badge/YAMNet-334155?style=flat-square)
![YOLOE](https://img.shields.io/badge/YOLOE-334155?style=flat-square)
![MobileCLIP2](https://img.shields.io/badge/MobileCLIP2-334155?style=flat-square)

**Frontend & Backend**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

**Data & Infrastructure**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-15803D?style=flat-square&logo=supabase&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## AI-Assisted Engineering

Codex, Claude Code, ChatGPT, MCP를 활용해 요구사항 명세부터 구현, 리뷰, 테스트, 배포까지 개발 흐름을 구성합니다. 에이전트별 작업 범위 분리, 컨텍스트 관리, 코드 교차 검토와 테스트를 통해 결과의 정확성과 안정성을 확보하는 데 집중합니다.

## GitHub Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=P-garam&theme=github_dark">
  <img alt="GitHub contribution activity" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=P-garam&theme=github">
</picture>

</div>
