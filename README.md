# 👋 안녕하세요, 9년 차 시니어 백엔드 엔지니어 이동옥 (ldk-hub) 입니다

<div align="left">

**Senior Backend Engineer (Java 17 · Spring Boot 3) & Practical AI Systems Builder**  
*"외부 장애가 전체 시스템으로 전이되지 않는 방어적 백엔드 아키텍처와, 실행계획·실측 데이터로 성능을 증명하는 엔지니어링을 지향합니다."*

[🌐 Technical Portfolio](https://ldk-hub.github.io/portfolio/) ·
[👤 개발자 소개 & 경력 (/about)](https://ldk-hub.github.io/about/) ·
[📰 AI위클리 (Live)](https://ldk-hub.github.io/ai-weekly/) ·
[✍️ LDK Devlog (기술 블로그)](https://ldk-hub.github.io/) ·
[📧 orm6711@gmail.com](mailto:orm6711@gmail.com)

</div>

---

## ⚡ Production Backend Highlights (현업 4대 핵심 엔지니어링 성과)
| 핵심 영역 | 엔지니어링 설계 및 문제 해결 (Architecture & Action) | 실측 성과 및 운영 임팩트 (Verified Impact) |
| :--- | :--- | :--- |
| **🛡️ 장애 격리 & 고가용성** | • Redis 장애 시 즉시 **`NoOpCache`(DB 직접 조회)**로 자동 전환하고 백그라운드 헬스체크로 복구 시 자동 재연결하는 커스텀 `CacheManager` 설계<br>• 외부 플랫폼(Meta oEmbed) 쿼터·약관 제약 대응 **전역 레이트리밋 Fail-Open(비차단 통과)** 설계 | • 목록 조회 API **7~9초 ➔ 0.3초 단축** (개발 환경 실측)<br>• 캐시 서버 다운 모의 테스트 장애 전파 **0건**<br>• 외부 API 한도 초과 시에도 캠페인 워크플로우 중단 **0건** |
| **🚀 실행계획 기반 DB 튜닝 & 배치** | • MySQL **`EXPLAIN` 실행계획 분석** 기반 복합·커버링 인덱스 재설계 및 무중단 온라인 DDL(**`ALGORITHM=INPLACE, LOCK=NONE`**) 적용<br>• 단일 서버 크론을 **AWS EventBridge + Spring Batch 5** 청크 처리로 전환, **Oracle ➔ PostgreSQL** PL/SQL 표준 SQL 재작성 이관 | • 대시보드 차트 쿼리 스캔 행 수 **약 1/30 축소**<br>• 시스템 내 동일 페이징 풀스캔 병목 **8개소 일괄 정비**<br>• 통계 전용 API 무중단 전환 및 **레거시 약 3,800줄 제거** |
| **🔒 멀티테넌트 보안 & 금융 정합성** | • 타 고객사 리소스 접근(IDOR)을 원천 차단하는 **단일 인가 인터셉터 계층** 및 JPA `AttributeConverter` **AES-256 컬럼 투명 암호화**<br>• 동시 가입 **TOCTOU DB 제약 차단**, 코스콤 **C++ 체결엔진 ↔ Java 미들웨어 JNI 연동** 및 구간별 트랜잭션 추적 웹 구축 | • 전사 보안검수·모의해킹 지적사항 **전수 해소**<br>• 신규 캠페인 서비스(2026.09 배포) `REQUIRES_NEW` 격리 및 **단위테스트 95개** 검증<br>• 가상 체결 극한 부하 테스트 통과 및 거래 정합성 보장 |
| **🤖 리딩 & 실무 AI 하네스** | • 사내 어드민 신설, 자동답장 코어 도메인(변경 PR 75%), 멀티 소셜 로그인(`Google / LINE OAuth2.1·OIDC / Naver`) 모듈화<br>• 개인 개발 환경 **Claude Code·MCP 엔지니어링 하네스**(도메인 스킬 10종·자동화 훅 4종) 구축 및 교차 검증 | • 팀 전체 PR 약 35%(**440건 작성·381건 머지**)<br>• 동료 PR **360건 심층 코드 리뷰** & 사내 위키 **70p+ 문서화**<br>• AI 보조 리뷰 보고서 **38건** 교차 검증 |

---

## 🏆 Featured Portfolio Projects (대표 프로젝트 3선)

| 프로젝트 | 문제 정의 (Problem) | 핵심 아키텍처 및 해결책 (Engineering Solution) | 핵심 지표 및 운영 특징 | 링크 |
|:---:|---|---|---|:---:|
| **📰 [AI위클리](https://ldk-hub.github.io/ai-weekly/)**<br><sub>AI Weekly</sub> | 쏟아지는 AI 정보 피로감, LLM 요약 시 환각(Hallucination) 및 오픈소스 공급망 악성 코드 위험 | • **8개 매체 결정적 수집** + 사실 메타데이터(Stars·URL·날짜) **Hard Override로 환각 0% 격리**<br>• 설치 진입점 정적 스캐너(`scan-install-entry.js`) 및 **비정상 스타 급증 감지(`isSuspiciousVelocity`)**<br>• `--validate` 품질 게이트, 3체급 스타보드 및 **`evidence/` 증빙 기반 벤치마크**<br>• **Signal Terminal (Dark) & Editorial Weekly (Light)** 듀얼 디자인 시스템 | • **4대 핵심 탭** (플러그인·뉴스·스타보드·점유율/성능)<br>• **610+개** 오픈소스 시계열 원장 추적<br>• GitHub Actions 무인 자동화, WCAG AA/AAA 준수 & 한/영(`EN/KO`) 전환<br>• 360px~1440px 반응형 모바일 최적화 (가로 넘침 0건) | [Live](https://ldk-hub.github.io/ai-weekly/)<br>[GitHub](https://github.com/ldk-hub/ai-weekly)<br>[Review](https://ldk-hub.github.io/project/ai/ai-weekly-review/) |
| **🎮 [BMAD Monitor](https://github.com/ldk-hub/bmad-2d-monitor)**<br><sub>2.5D AI Monitor</sub> | 텍스트 로그 중심의 다중 AI 에이전트 협업 상태 가시성 부족 및 DOM 렌더링 프레임 저하 | • **Konva.js(2D Canvas)** 기반 가상 오피스 뷰어로 DOM 리플로우 병목 해소<br>• 동적 Y좌표 기반 **Y-Sorting 깊이 정렬** 및 **FSM 상태-모션 동기화**<br>• Spring AI + PostgreSQL `pgvector` 기반 사고 로그 벡터 유사도 검색 | • **60FPS** 실시간 픽셀아트 렌더링<br>• 에이전트 상태 전이 무결성 및 코사인 유사도 로그 추적 | [GitHub](https://github.com/ldk-hub/bmad-2d-monitor)<br>[Review](https://ldk-hub.github.io/project/ai/bmad-ai-monitor-system/) |
| **📊 [DashBoard](https://github.com/ldk-hub/DashBoard)**<br><sub>Integrated Ops</sub> | 상용 DB 라이선스 부담, 다중 테이블 조회 시 JPA N+1 병목 및 외부 서드파티 API 결합도 | • **Oracle ➔ PostgreSQL** 전면 이관 및 JPA **`Fetch Join` N+1 최적화**<br>• 서드파티 API **Spring Boot Proxy 캡슐화**로 CORS 및 외부 의존성 격리<br>• `SpotBugs` 정적 보안 취약점 6건 패치 & WebSocket 실시간 메트릭 관제 | • 이기종 DB 무중단 전환 완료<br>• 다중 서브시스템 실시간 하드웨어 자원 관제 | [GitHub](https://github.com/ldk-hub/DashBoard)<br>[Review](https://ldk-hub.github.io/%EB%8C%80%EC%8B%9C%EB%B3%B4%EB%93%9C/realtime_system/) |

---

## 🛠 Tech Stack

### ⚙️ Back-end & Architecture
![Java 17](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot 3](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Spring Batch 5](https://img.shields.io/badge/Spring_Batch_5-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![JPA / Hibernate](https://img.shields.io/badge/JPA_%2F_Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![QueryDSL](https://img.shields.io/badge/QueryDSL_5-007ACC?style=for-the-badge)

### 🗄️ Database, Cache & Cloud Infra
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_(pgvector)-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis_%2F_Valkey-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_(ECS%20%C2%B7%20S3%20%C2%B7%20EventBridge)-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![MS Azure](https://img.shields.io/badge/MS_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

### 🧠 AI Engineering, DevOps & Web
![Claude Code](https://img.shields.io/badge/Claude_Code_%2F_MCP-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Vite 8](https://img.shields.io/badge/Vite_8-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vue / Nuxt 3](https://img.shields.io/badge/Nuxt_3_%2F_Vue_3-00DC82?style=for-the-badge&logo=nuxtdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)

---

## 📊 GitHub Activity & Stats

<div align="center">
  <img src="https://github-readme-stats-eight-theta.vercel.app/api?username=ldk-hub&show_icons=true&theme=radical&hide_border=true&title_color=D97757&icon_color=D97757&text_color=9E9E9E&bg_color=0D1117" height="165" alt="ldk-hub GitHub Stats" />
  <img src="https://streak-stats.demolab.com/?user=ldk-hub&theme=radical&hide_border=true&border_radius=5&background=0D1117&ring=D97757&fire=D97757&currStreakLabel=D97757" height="165" alt="ldk-hub GitHub Streak" />
</div>

<div align="center">
  <img src="https://github-readme-stats-eight-theta.vercel.app/api/top-langs/?username=ldk-hub&layout=compact&theme=radical&hide_border=true&title_color=D97757&text_color=9E9E9E&bg_color=0D1117" height="145" alt="Top Languages" />
</div>
