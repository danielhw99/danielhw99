<div align="center">

# 이형욱 | HYUNG WOOK LEE

**Junior Backend Developer**

Java · Spring Boot · SQL · REST API

안녕하세요. 사용자의 불편함을 개선하고 시스템 고도화에 기여하는 백엔드 개발자 이형욱입니다.

[![Resume](https://img.shields.io/badge/Resume-24292F?style=flat-square&logo=notion&logoColor=white)](https://dull-revolve-bfe.notion.site/30ff80e55e70807286bcf78af634e399?source=copy_link)
[![Velog](https://img.shields.io/badge/Velog-20C997?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@danielhw99)
[![Email](https://img.shields.io/badge/Email-64748B?style=flat-square&logo=gmail&logoColor=white)](mailto:danielhw99@gmail.com)

</div>

## About me

Java와 Spring Boot를 중심으로 백엔드 API를 설계하고, 데이터의 정합성과 유지보수성을 고민합니다. 팀 프로젝트에서는 API 설계와 서비스 간 연동을 경험했고, 개인 프로젝트에서는 실제 서비스 운영까지 경험하고 있습니다. AI를 적극 활용하되 코드의 동작을 이해하고 결과를 검증하며, 코드 품질에 책임을 지고자 합니다.

## Featured projects

### 01. MoneySheet · 월별 예산 관리 서비스
**Personal project · Live service · AI-assisted development** | 2026.10 – Present

- 고정지출과 가용 예산을 구분하는 월별 예산·지출 관리 정책 설계, AI 활용 구현·운영
- Idempotency-Key와 DB 트랜잭션으로 동일 요청 재시도 시 중복 저장 방지 (격리 MySQL 검증: 2건 → 1건, 동일 ID 반환)
- 월 예산 지급 합계 GROUP BY 일괄 조회 (고정비 15항목: 쿼리 15회 → 1회, 개발 DB 조회 구간 3회 평균 583ms → 24ms, 95.9% 감소)
- Ubuntu, Caddy, Docker Compose 및 GitHub Actions·GHCR 기반 배포, 단위·통합·회귀 테스트와 모니터링

`Spring Boot` `MySQL` `React` `TypeScript` `PWA` `Caddy` `Docker` `CI/CD`  ·  [Live service ↗](https://moneysheet.site/) · [Backend](https://github.com/danielhw99/moneysheet) · [Frontend](https://github.com/danielhw99/moneysheet_FE)

### 02. FreeBridge · 프리랜서 매칭 및 CRM
**Team project · Backend · AI-assisted development** | 2026.01 – 2026.03

- 프리랜서·고용주 마이페이지 및 CRM API 설계·구현, 프론트엔드 연동 (AI 활용)
- 도메인 조회 인터페이스로 사용자 정보·리뷰 평점·프로젝트 통계를 통합해 CRM 알림 조건 판단
- JPQL·Projection 기반 조회, paymentId로 결제 검증을 요청하고 그 결과에 따라 구독 등급 업그레이드 처리
- 예외 처리와 단위 테스트 작성, PR 기반 협업

`Java` `Spring Boot` `JPA` `MySQL` `Redis`  ·  [Repository ↗](https://github.com/20250918-beyond-SW-Camp-21th/beyond-SW-21th-Final-4team-BE)

### 03. Chagok · MSA 기반 주차 예약 플랫폼
**Team project · Backend** | 2025.11 – 2025.12

- reservation-service 도메인 설계 및 예약 생성·조회·시작·종료 API 구현
- 주차장 정보 조회·기본 이용 시간 설정, 예약 시간 중복 검증 및 JPA 트랜잭션
- Spring Cloud OpenFeign을 통한 주차장·결제·리뷰 서비스 연동

`Java` `Spring Boot` `JPA` `OpenFeign` `MySQL`  ·  [Repository ↗](https://github.com/20250918-beyond-SW-Camp-21th/beyond-SW-21th-second-1team)

## Tech stack

| Area | Technologies |
| :--- | :--- |
| Backend | ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) `JPA` `REST API` |
| Data | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) `MariaDB` `SQL` |
| DevOps | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) `GitHub Actions` `Jenkins` |
| Collaboration | `Git` `GitHub` `Jira` `Swagger` |

## Education & certification

- **한양대학교** · 컴퓨터소프트웨어학부 (2025.08 졸업)
- **한화시스템 BEYOND SW Camp 21기** · 960시간 (2025.09 – 2026.03)
- **정보처리기사** · 한국산업인력공단 (2026.12)

<details>
<summary><b>Additional project · Compiler Optimization Automation</b></summary>
<br>

LLVM 및 CompilerGym 기반 컴파일러 최적화 자동화 캡스톤 프로젝트 (2024.03 – 2024.12). 실행 환경 구성, 최적화 탐색 실험 및 결과 분석을 수행했습니다.

</details>

---

<sub>More about my work → <a href="https://dull-revolve-bfe.notion.site/30ff80e55e70807286bcf78af634e399?source=copy_link">Resume & Portfolio</a> · <a href="https://velog.io/@danielhw99">Engineering notes</a></sub>
