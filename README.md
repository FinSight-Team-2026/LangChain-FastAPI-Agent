# 📈 MOOD ON (FinSight)

## 📌 Overview

<img width="800" alt="그림26" src="[https://github.com/user-attachments/assets/d41f6564-3447-4800-94ab-3451f0f0507b](https://github.com/user-attachments/assets/d41f6564-3447-4800-94ab-3451f0f0507b)" />

주식 종목별 시세와 뉴스 데이터를 수집하고 AI 기반 감성 분석을 통해 투자 정보를 통합 제공하는 웹 기반 주식 투자 지원 플랫폼입니다. 종목별 주가 흐름과 뉴스 감성 분석 결과를 대시보드에서 확인하고, 시장 대비 수익률 및 AI 분석 정보를 비교할 수 있도록 구성했습니다.

- **개발 기간:** 2026.10.28 – 2026.11.20
- **개발 인원:** 팀 프로젝트
- **담당 역할:** 주식 데이터 수집 로직 및 대시보드 연동
- **주요 기능:** 실시간 주가 조회, 종목별 주가 차트, 뉴스 수집·감성 분석·AI 요약, 시장 대비 수익률 시각화, AI 종목 분석 및 작업 상태 조회, 관심 종목·마이페이지

---

## 🛠️ Tech Stack

| 구분 | 기술 |
| --- | --- |
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS |
| **Backend** | Java 21, Spring Boot 3.2, Spring Security, JWT, MyBatis |
| **AI Service** | Python 3.10, FastAPI, LangChain, Google Gemini |
| **Database** | MySQL 8.0 (`mood_on_db`) |
| **External API** | KIS Open API (한국투자증권), NAVER API HUB (네이버 뉴스), Google Gemini API |
| **Tool & VCS** | Visual Studio Code, Swagger UI, Git, GitHub |

---

## 💡 Contribution

프로젝트에서 **주식 데이터 수집 로직과 대시보드 연동**을 담당했습니다. 외부 주식 데이터를 서비스에서 활용할 수 있도록 조회 로직을 구현하고, 수집한 데이터가 대시보드의 종목별 시세 및 차트에 표시되도록 연동했습니다.

- **주식 데이터 연동:** 외부 주식 데이터 API를 활용한 종목별 시세 및 주가 데이터 조회·연동
- **시장 데이터 처리:** 종목별 주가 데이터와 KOSPI 지수 데이터를 대시보드에서 활용할 수 있도록 처리
- **대시보드 연동:** 종목 시세 및 시장 데이터를 프론트엔드 화면에 전달하고 시각화 기능과 연동
- **데이터 조회 기능:** 종목별 주가 및 기간별 데이터 조회 기능 구현
- **협업 및 형상 관리:** GitHub 브랜치 기반 기능 개발 및 팀원 간 코드 통합

---

## 🏗️ Architecture

<img width="850" alt="그림24" src="[https://github.com/user-attachments/assets/9716ceba-9bb7-43a9-b650-7321896737b3](https://github.com/user-attachments/assets/9716ceba-9bb7-43a9-b650-7321896737b3)" />

`React 18` 기반 프론트엔드, `Spring Boot 3.2` 백엔드, `FastAPI` AI 서비스 및 `MySQL 8.0` 데이터베이스로 구성된 구조입니다. 사용자 요청은 REST API를 거쳐 백엔드와 AI 서비스로 전달되며, 시세·뉴스·감성 분석 데이터가 데이터베이스에 저장·조회됩니다.

- **Frontend Tier:** `React 18`, `Vite`, `TypeScript`, `Tailwind CSS` 기반 웹 UI 및 `HTTP/HTTPS` 통신
- **Backend Tier:** `Spring Boot 3.2` (`Java 21`) 기반 `Security Filter Chain`(JWT 인증/인가), `@RestController`·`DTO`, `@Service`·`@Transactional`, `MyBatis Mapper` (Mapper XML), `KIS Open API` 연동 및 대시보드 데이터 구성
- **AI Tier:** `FastAPI` (`Python 3.10`) 기반 뉴스 수집(`NAVER API HUB`), 관련성 판단, 감성 분석(`LangChain + Gemini`), 감성 점수·7일 통계, 뉴스 요약, AI 최종 결론 및 `Swagger UI` 제공
- **Database Tier:** `MySQL 8.0` 기반 사용자(`users`), 관심 종목(`favorites`), 종목(`stocks`), 일별 시세(`stock_prices`), 일별 감성 집계(`stock_daily_sentiment`), 수집 뉴스(`news_articles`), 기사 감성 분석(`news_sentiments`) 데이터 관리
- **External APIs:** `KIS Open API`, `NAVER API HUB` (네이버 뉴스 검색 API), `Google Gemini API` 연동

---

### Database ERD

<!-- ERD 다이어그램 이미지 삽입 -->

- **사용자 및 관심 종목:** `users`와 `favorites`를 통해 사용자별 관심 종목(`stock_code`) 관리
- **종목 및 일별 시세:** `stocks`를 기준으로 일별 시세(`stock_prices`) 데이터 관리
- **뉴스 및 감성 분석:** `stocks`와 연결된 수집 기사(`news_articles`), 기사별 감성·요약 결과(`news_sentiments`), 종목별 일별 감성 집계(`stock_daily_sentiment`) 구조

---

## 🖼️ UI & Visualization

메인 대시보드에서 종목별 주가·시장 현황, 뉴스 감성·주가·KOSPI 비교, AI 뉴스 감성 분석, 뉴스 세 줄 요약, AI 투자 가이드를 한눈에 확인할 수 있도록 구성했습니다.

- **메인 대시보드 - 종목별 주가 및 시장 현황:** 오늘의 주식 용어, 주요 5대 핵심 종목(NAVER, 삼성전자, 삼성전기, 현대차, SK하이닉스) 조회, 선택한 종목의 현재가·등락폭·변동률·AI 감성 점수 확인
  <img width="750" alt="image" src="[https://github.com/user-attachments/assets/404d63a9-2672-4186-81b2-fc0541bc8f53](https://github.com/user-attachments/assets/404d63a9-2672-4186-81b2-fc0541bc8f53)" />

- **메인 대시보드 - 뉴스 감성·주가·KOSPI 비교:** 날짜별 AI 감성 지수 시각화, 종목 주가와 KOSPI 지수 비교, 최근 7일간 추이 및 마우스 오버 상세 수치 확인
  <img width="750" alt="image" src="[https://github.com/user-attachments/assets/8c2f3802-2b77-418a-ac00-0cb730f5670d](https://github.com/user-attachments/assets/8c2f3802-2b77-418a-ac00-0cb730f5670d)" />

- **메인 대시보드 - AI뉴스 감성 분석:** 실시간 감성 지수 및 긍정·중립·부정 기사 비율 시각화, 시장 지수 대비 변동 흐름과 AI 안심 방어 가이드 제공
  <img width="650" alt="image" src="[https://github.com/user-attachments/assets/39449a83-af2c-44a0-9a41-c3735050db28](https://github.com/user-attachments/assets/39449a83-af2c-44a0-9a41-c3735050db28)" />

- **메인 대시보드 - 뉴스 세 줄 요약:** 실시간 경제·증권 뉴스의 핵심 내용을 3줄 요약으로 제공
  <img width="650" alt="image" src="[https://github.com/user-attachments/assets/81f1b3a1-040e-444d-8e01-2dc1bbd842b0](https://github.com/user-attachments/assets/81f1b3a1-040e-444d-8e01-2dc1bbd842b0)" />

- **메인 대시보드 - AI뉴스 감성 분석 및 투자 가이드:** AI 최종 분석 결론 및 추천 포지션, 지지선·목표 저항선 등 분할 매수·리스크 관리 가이드 제공
  <img width="800" alt="image" src="[https://github.com/user-attachments/assets/e6f2632a-d76e-4e1f-9e7f-41f1ebac0df1](https://github.com/user-attachments/assets/e6f2632a-d76e-4e1f-9e7f-41f1ebac0df1)" />

---

## ⚙️ API & Execution Guide

### 주요 AI API

| Method | Endpoint | 설명 |
| --- | --- | --- |
| `GET` | `/api/ai/health` | AI 서비스 상태 확인 |
| `POST` | `/api/ai/analyze/{stock_code}` | 종목 뉴스 분석 작업 요청 |
| `GET` | `/api/ai/jobs/{job_id}` | 분석 작업 상태 조회 |
| `GET` | `/api/ai/prediction/{stock_code}?as_of_date=YYYY-MM-DD` | 기준일 기준 주가 방향 분석 |
| `GET` | `/api/ai/news-summary/{stock_code}?limit=5` | 최근 뉴스 요약 조회 |
| `GET` | `/api/ai/final-conclusion/{stock_code}` | 뉴스 및 시장 데이터를 이용한 최종 분석 |

### 실행 및 환경 설정 참고

- **사전 준비:** Java 21, Node.js 및 npm(Vite 8 실행 가능 버전), Python 3.10 이상, MySQL, Google Gemini·네이버 뉴스 API 키(시세 연동 시 한국투자증권 Open API 키) 필요
- **DB 초기 데이터:** 종목 테이블 생성 후 `source backend/insert_stocks.sql;`로 초기 종목 데이터 삽입(전체 스키마 생성 파일 아님)
- **환경변수 관리:** `ai/.env`(`DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `GOOGLE_API_KEY`, `NAVER_CLIENT_ID`, `NAVER_CLIENT_SECRET`, `SPRING_BOOT_URL`)와 Spring Boot 설정·API 키는 민감 정보이므로 Git 커밋 금지
- **서비스 포트 및 연동 주의:** Frontend(`localhost:3000`)는 Spring Boot(`localhost:8080`)와 통신하며, `AiAnalysisController`는 기본 `localhost:8001`을 사용하고 `SentimentAiClientService`는 `localhost:8000`을 사용하므로 실행 환경에 맞게 포트를 일치시켜야 함
- **스케줄러 실행:** `ai` 디렉터리에서 `python news_scheduler.py --once`로 1회 실행 가능하며, 주기 실행 간격은 `NEWS_CRAWL_INTERVAL_HOURS`(기본 2시간)로 설정

```powershell
# 1. AI API 실행 (ai/)
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install fastapi "uvicorn[standard]" python-dotenv mysql-connector-python requests langchain-google-genai
python -m uvicorn ai_api:app --reload --host 0.0.0.0 --port 8001

# 2. Backend 실행 (backend/)
.\gradlew.bat test
.\gradlew.bat bootRun

# 3. Frontend 실행 (frontend/)
npm run dev
npm run lint
npm run build

LangChain-FastAPI-Agent/
├── .vscode/
├── ai/
├── backend/
├── db/
├── frontend/
├── .gitignore
└── README.md
