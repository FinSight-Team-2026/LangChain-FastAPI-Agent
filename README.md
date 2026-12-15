# MOOD ON

> **FinSight — Financial + Insight**
> 주식 시세와 뉴스 감성 분석을 한곳에서 확인하는 투자 정보 대시보드

MOOD ON은 주식 종목별 시세·뉴스·감성 데이터를 모아 대시보드로 제공하는 웹 애플리케이션입니다. AI 서비스는 뉴스의 종목 관련성 및 긍정·중립·부정 감성을 분석하고, 요약과 종목 분석 결과를 제공합니다.

## 주요 기능

- 종목별 현재 시세와 기간별 주가 차트 조회
- 뉴스 수집, 종목 관련성 판별, 감성 분류 및 요약
- 종목별 일간 감성 통계와 시장 대비 수익률 시각화
- AI 분석 작업 접수 및 상태 조회
- 종목별 주가 방향 분석 및 뉴스 기반 최종 결론
- 관심 종목, 사용자 계정 및 마이페이지

> 분석 결과는 참고 정보이며 투자 권유나 수익을 보장하지 않습니다.

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Backend | Java 21, Spring Boot 3, Spring Data JPA, Spring Security |
| AI API | Python, FastAPI, LangChain, Google Gemini |
| Database | MySQL |
| 외부 데이터 | 네이버 뉴스 검색 API, 한국투자증권 Open API |

## 아키텍처

```text
┌─────────────────────┐       ┌──────────────────────────┐
│ React / Vite        │ ────▶ │ Spring Boot API          │
│ localhost:3000      │       │ localhost:8080           │
└─────────────────────┘       └────────────┬─────────────┘
                                            │
                         ┌──────────────────┴─────────────────┐
                         ▼                                    ▼
                ┌─────────────────┐                  ┌────────────────┐
                │ MySQL           │                  │ FastAPI / AI   │
                │ mood_on_db      │                  │ localhost:8001 │
                └─────────────────┘                  └────────────────┘
