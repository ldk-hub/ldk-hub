<div align="center">

# 이동옥 <sub>· ldk-hub</sub>

**9년 차 시니어 백엔드 엔지니어 (Java 17 · Spring Boot 3) & 실전 AI 시스템 빌더**  
장애가 전파되지 않는 방어적 백엔드 아키텍처와, 실행계획·실측 데이터로 검증하는 엔지니어링을 지향합니다.

[🌐 Portfolio](https://ldk-hub.github.io/portfolio/) ·
[👤 About](https://ldk-hub.github.io/about/) ·
[📰 AI위클리 (Live)](https://ldk-hub.github.io/ai-weekly/) ·
[⚡ 30초 브리핑](https://ldk-hub.github.io/ai-weekly/briefing) ·
[✍️ Devlog](https://ldk-hub.github.io/) ·
[📧 orm6711@gmail.com](mailto:orm6711@gmail.com)

</div>

---

## ⚡ 3초 핵심 요약

| 경력 · 도메인 | 응답 · DB 튜닝 | 팀 기여 · 보안 | AI 시스템 운영 |
| :---: | :---: | :---: | :---: |
| **9년 차 BE (4개사)** | **7~9초 → 0.3초** | **PR 440 · 리뷰 360** | **630 OSS · 운영비 0원** |
| 글로벌 SaaS · 금융 · 클라우드 | 스캔 행 **1/30** · 장애 전파 **0건** | 모의해킹 **전수 해소** · 테스트 **95개** | AI위클리 **467+커밋** · 테스트 **13/13** |

| 영역 | 실측 성과 | 핵심 설계 · 기술 근거 |
| :--- | :--- | :--- |
| **🛡️ 장애 격리 · 가용성** | 조회 API **7~9초 → 0.3초**, 장애 전파 **0건** | Redis 다운 시 `NoOpCache` 자동 전환·헬스체크 복구 `CacheManager`, 외부 API 레이트리밋 Fail-Open 설계 |
| **🚀 DB 튜닝 · 배치** | 스캔 행 **1/30**, 페이징 병목 **8곳** 정비, 레거시 **3,800줄** 제거 | MySQL `EXPLAIN` 복합·커버링 인덱스 + 무중단 DDL(`INPLACE/NONE`), EventBridge + Spring Batch 5, Oracle → PostgreSQL 이관 |
| **🔒 보안 · 정합성** | 모의해킹·보안검수 **전수 해소**, 단위테스트 **95개** 검증 | 멀티테넌트 IDOR 단일 인가 인터셉터, JPA AES-256 컬럼 암호화, TOCTOU DB 제약, C++ 체결엔진 ↔ Java JNI 연동 |
| **🤖 리딩 · AI 하네스** | PR **440건(381 머지)**, 리뷰 **360건**, 위키 **70p+** | 어드민 신설 · 자동답장 코어(PR 75%) · 멀티 OAuth2.1/OIDC 모듈화, Claude Code·MCP 하네스(스킬 10 · 훅 4) 구축 |

---

## 🚀 대표 프로젝트

| 프로젝트 | 핵심 지표 · 아키텍처 하이라이트 | 링크 |
| :--- | :--- | :---: |
| **📰 AI위클리**<br><sub>AI 동향 · 스타 · 모델 통합 포털</sub> | **6대 메인 탭**(30초 브리핑 · 플러그인 · 10매체 뉴스 1,368건 · 소셜 469건 · **630 활성 OSS** 130일 스타보드 · **Benchmarks 2.0 파레토 콕핏**) + 3D 위클리랜드 · Scrapling 스텔스 수집 · `tokentab` 드로퍼 정적 차단 · **운영비 0원 · 467+커밋 · 테스트 13/13 PASS** | [Live](https://ldk-hub.github.io/ai-weekly/) · [브리핑](https://ldk-hub.github.io/ai-weekly/briefing) · [Repo](https://github.com/ldk-hub/ai-weekly) · [Review](https://ldk-hub.github.io/project/ai/ai-weekly-review/) |
| **🎮 BMAD Monitor**<br><sub>2.5D AI 에이전트 관제</sub> | Konva.js 2D Canvas **60FPS** 렌더링(DOM 리플로우 해소) · 동적 Y-Sorting 깊이 정렬 · FSM 상태-모션 동기화 · Spring AI + `pgvector` 사고 로그 벡터 검색 | [Repo](https://github.com/ldk-hub/bmad-2d-monitor) · [Review](https://ldk-hub.github.io/project/ai/bmad-ai-monitor-system/) |
| **📊 DashBoard**<br><sub>엔터프라이즈 실시간 관제</sub> | Oracle → PostgreSQL 무중단 이관 · JPA `Fetch Join` N+1 최적화 · Spring Boot Proxy 외부 API 격리 · `SpotBugs` 취약점 6건 패치 · WebSocket 실시간 관제 | [Repo](https://github.com/ldk-hub/DashBoard) · [Review](https://ldk-hub.github.io/%EB%8C%80%EC%8B%9C%EB%B3%B4%EB%93%9C/realtime_system/) |

---

## 🛠 Core Tech Stack

| 분야 | 기술 스택 |
| :--- | :--- |
| **Backend** | ![Java 17](https://img.shields.io/badge/Java_17-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot 3](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white) ![Spring Batch 5](https://img.shields.io/badge/Spring_Batch_5-6DB33F?style=flat-square&logo=spring&logoColor=white) ![JPA / QueryDSL](https://img.shields.io/badge/JPA_%2F_QueryDSL-59666C?style=flat-square&logo=hibernate&logoColor=white) |
| **Data & Infra** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_(pgvector)-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis_%2F_Valkey-DC382D?style=flat-square&logo=redis&logoColor=white) ![AWS](https://img.shields.io/badge/AWS_(ECS%20%C2%B7%20S3%20%C2%B7%20EventBridge)-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) |
| **AI & Web** | ![Claude Code / MCP](https://img.shields.io/badge/Claude_Code_%2F_MCP-D97757?style=flat-square&logo=anthropic&logoColor=white) ![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?style=flat-square&logo=spring&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![React / Nuxt 3](https://img.shields.io/badge/React_%2F_Nuxt_3-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |

---

## 📈 GitHub Activity

<div align="center">
  <img src="https://github-readme-stats-eight-theta.vercel.app/api?username=ldk-hub&show_icons=true&theme=radical&hide_border=true&title_color=D97757&icon_color=D97757&text_color=9E9E9E&bg_color=0D1117" height="160" alt="ldk-hub GitHub Stats" />
  <img src="https://streak-stats.demolab.com/?user=ldk-hub&theme=radical&hide_border=true&border_radius=5&background=0D1117&ring=D97757&fire=D97757&currStreakLabel=D97757" height="160" alt="ldk-hub GitHub Streak" />
</div>
