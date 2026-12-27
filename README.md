# 안녕하세요, Talking Potato입니다

> 어제보다 오늘 하나 더 돌아가게 만드는 사람

📧 minky5004@gmail.com · 📎 [Notion 포트폴리오](https://app.notion.com/p/3e47b7516d7c81d6a7f3f25679b36ca3)

---

## Team Projects

- **[실시간 역경매 서비스](https://github.com/GigaMak2/auction)** (2026.04 – 2026.05 · 4인 팀)
  구매자가 물품을 등록하면 판매자들이 경쟁적으로 가격을 낮춰 입찰하는 역경매 플랫폼. 내 담당 — **AI 상담 챗봇 · 채팅 · 이미지 업로드 · 모니터링**
    - **AI 상담 챗봇** — Spring AI Tool Calling 경매·입찰 조회 · 판매자 후기 pgvector RAG · SSE 토큰 스트리밍
    - **대화 맥락 캐시** — 최근 20개 메시지 Redis 보관 · 캐시 미스 시 DB 조회 · TTL 24시간
    - **리뷰 이미지 업로드** — 서버를 거치지 않는 S3 presigned URL 직접 업로드 · CloudFront 제공
    - **모니터링** — Prometheus · Grafana 지표 수집 · 대시보드 · Grafana Cloud → Amazon Managed Prometheus 이전

- **[공연 예매 서비스](https://github.com/spring-plus-MIT/ticketing-project)** (2026.03 · 5인 팀)
  공연 검색부터 예매·결제까지 다루는 서비스. 내 담당 — **실시간 채팅 · 공연·회차 관리 · 만료 예약 취소**
    - **실시간 채팅** — WebSocket(STOMP) · Redis Pub/Sub 메시지 전달 · 연결 단계 JWT 인증
    - **공연·회차 관리** — 관리자 등록·수정·삭제 API
    - **만료 예약 취소** — 결제 대기 시간이 지난 예약을 1분마다 취소하는 스케줄러

- **[결제 시스템](https://github.com/ASAP-End1/payment-api-system)** (2026.02 · 팀 프로젝트)
  포트원 결제를 붙인 커머스 백엔드. 내 담당 — **결제 확정 · 웹훅**
    - **결제 확정** — 포트원 조회 금액과 주문 금액 대조 · 내부 처리 실패 시 결제를 취소하는 보상 트랜잭션
    - **중복 처리 방지** — 결제 행 잠금 후 상태 확인 · 웹훅 ID 저장으로 같은 웹훅 무시

---

## Projects

- **[study-log](https://github.com/minky5004/study-log)** (2026.08 – Present)
  공부 세션 기록 + 검색·통계 웹 애플리케이션. 포트폴리오 중 유일하게 **Spring Boot 4.1** 실서비스로 [배포](https://study-log-n6ez.onrender.com)(무료 티어 · 첫 접속 기동 대기 약 3분) · CI 연동
    - 날짜·분야·태그별로 공부 시간을 기록하고, 로그인 없이도 잔디 그래프·주간 추이·분야별 통계로 쌓인 기록을 되짚어볼 수 있는 개인용 학습 기록 서비스
    - 스택: Spring Boot · Spring Security · Spring Data JPA · Thymeleaf · PostgreSQL · Testcontainers

- **[daily-log-bot](https://github.com/minky5004/daily-log-bot)** (2026.08 – Present)
  study-log에 하루 한 번 전날 커밋·PR을 TIL로 자동 게시 — study-log를 직접 채우는 짝 프로젝트. 프레임워크 없이 HttpClient+Jackson 직접 구현
    - 전날 GitHub 활동(커밋·PR)을 계정 전체에서 모아 Gemini로 요약하고, study-log에 자동 업로드까지 마치는 무인 파이프라인
    - 스택: Java 21 · HttpClient · Jackson · Gemini API

- **[ai-cards-news](https://minky5004.github.io/ai-cards-news/)** (2026.07 – Present)
  수집부터 발행까지 하루 한 편 자동으로 도는 AI 뉴스 카드 파이프라인. GitHub Pages 정적 배포 · 2026.07.28~12.13 139일 연속 발행(일부 수동 재실행 포함)
    - 뉴스 수집 → 본문 추출 → LLM 카피라이팅 → 카드 이미지 렌더링 → 정적 사이트 배포까지, 사람이 매일 고르던 큐레이션을 통째로 자동화
    - 스택: Gemini API · Playwright · Astro · GitHub Actions

- **[flowdiffmap](https://github.com/minky5004/flowdiffmap)** (2026.09)
  Java 프로젝트에 커밋할 때마다, 그 커밋으로 달라진 호출 흐름을 색칠한 그림(Mermaid)으로 남기는 도구. 앱 실행 없는 소스 정적 분석 · CI 연동
    - Spring Boot 는 Controller → Service → Repository · 그 밖의 리포는 main·리스너 진입점부터 따라간 호출 관계 — PostgreSQL 커밋별 스냅샷과 부모 커밋 비교로 추가·삭제·본문 변경만 칠한 그림
    - 스택: Java 21 · JavaParser · PostgreSQL(JDBC) · Testcontainers

- **[steam-link-bridge](https://github.com/minky5004/steam-link-bridge)** (2026.12)
  크롬에서 연 스팀 웹 페이지를 스팀 앱으로 넘기고, 남은 탭을 정리해 주는 도구. 크롬 확장 + Java 프로그램(Native Messaging) · CI 연동
    - 호스트가 스팀을 직접 띄우는 구조 — 크롬 확인창 없는 전환 · 기동 성공 응답을 받은 탭만 정리
    - 스택: Java 21 · Jackson · Chrome Native Messaging · Manifest V3

---

## Learning

- **[Mario_RL_Project](https://github.com/minky5004/Mario_RL_Project)** (2026.06 – 2026.07)
  강화학습 공부 기록. Java(두뇌) ↔ Python(게임 환경) TCP 소켓 연결, 12개 두뇌를 같은 환경·5시드 분포로 DAY 20회(약 한 달) 비교·강화
    - 상태를 **두 테이블 합산**(위치 무시 테이블 + 위치 포함 테이블)으로 설계 — 일반화와 안정화를 동시에 얻어 클리어 횟수 3회 → 17회로 개선
    - 스택: Java 17 · Gson · Python · gym-super-mario-bros · Docker

- **[ai-study](https://github.com/minky5004/ai-study)** (2026.09 – 2026.10)
  작은 언어모델 밑바닥 구현 공부 기록. 직접 짠 토크나이저 · 모델 · 학습 루프 · 생성 — 한국어 일상 대화 11,823쌍 · 파라미터 500만 대화 모델
    - LLM 부품 4종(RMSNorm · RoPE · SwiGLU · SDPA) 교체 + weight tying 추가 · **한 번에 하나씩 · 시드 3개 비교** — weight tying 으로 파라미터 526만 → 500만 · 검증 손실 1.687 → 1.658
    - 스택: Python · PyTorch · uv · matplotlib

---

## TechStack

### Language
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)

### Backend
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&logo=thymeleaf&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket_%28STOMP%29-010101?style=flat-square)

### Data & Infra
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)

### AI / LLM
![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Gemini API](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white)

### Cloud & DevOps
![AWS](https://img.shields.io/badge/AWS_%28S3_%C2%B7_CloudFront%29-232F3E?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white)

### Test & Build
![JUnit](https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white)
![Testcontainers](https://img.shields.io/badge/Testcontainers-2496ED?style=flat-square&logo=testcontainers&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)

### Web
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white)

---

## Education

- **내일배움캠프 Spring 백엔드 트랙** (2025.11 – 2026.05)

---

## GitHub Stats

![GitHub Streak](https://github-readme-streak-stats-eight.vercel.app?user=minky5004&theme=default)
