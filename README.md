# 📈 MOOD ON (FinSight)

## 📌 Overview

<img width="1444" height="767" alt="그림26" src="https://github.com/user-attachments/assets/d41f6564-3447-4800-94ab-3451f0f0507b" />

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

<img width="5354" height="2724" alt="그림24" src="https://github.com/user-attachments/assets/9716ceba-9bb7-43a9-b650-7321896737b3" />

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

사용자가 종목별 주가 흐름과 뉴스 분석 결과를 한 화면에서 확인할 수 있도록 대시보드를 구성했습니다. 시세 및 차트, 뉴스 감성 분석, 시장 대비 수익률 등의 정보를 시각화하고 관심 종목과 종목별 상세 분석 기능을 제공합니다.

- **통합 대시보드:** 주요 종목 시세와 시장 현황 및 투자 정보 요약

  <!-- 통합 대시보드 이미지 삽입 -->

- **종목별 시세 및 차트:** 종목별 현재 시세와 기간별 주가 흐름 확인

  <!-- 종목별 시세 및 차트 이미지 삽입 -->

- **시장 대비 수익률:** 종목별 수익률과 KOSPI 지수 비교 및 시각화

  <!-- 시장 대비 수익률 이미지 삽입 -->

- **뉴스 감성 분석:** 종목 관련 뉴스의 긍정·중립·부정 감성 통계 및 감성 비교

<img width="1174" height="991" alt="image" src="https://github.com/user-attachments/assets/86fcc3de-b1f8-4477-bbc5-d6fe382492bf" />

- **AI 뉴스 요약:** 종목별 주요 뉴스 요약 및 분석 결과 확인

  <!-- AI 뉴스 요약 이미지 삽입 -->

- **종목 상세 분석:** 주가 방향 분석과 뉴스 기반 최종 분석 결과 제공

  <!-- 종목 상세 분석 이미지 삽입 -->

- **관심 종목 및 사용자 관리:** 관심 종목 등록·조회와 사용자 계정 및 마이페이지 기능

  <!-- 관심 종목 및 사용자 관리 이미지 삽입 -->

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



