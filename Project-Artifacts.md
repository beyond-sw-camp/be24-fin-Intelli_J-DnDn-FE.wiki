# 📎 프로젝트 산출물

DnDn 프로젝트 진행 과정에서 작성한 기획, 설계, 화면, 테스트, 발표 자료를 정리하는 페이지입니다.  
각 산출물은 프로젝트의 기획 의도, 기능 구현 기준, 화면 흐름, 테스트 결과를 확인하기 위한 문서입니다.

---

<details open>
<summary><h2>1. 산출물 구성 기준</h2></summary>

프로젝트 산출물은 다음 기준으로 분류합니다.

```text
프로젝트 문서
  ├─ 기획서
  ├─ WBS
  ├─ 요구사항 명세서
  ├─ 화면 설계서
  └─ Figma

설계 산출물
  ├─ ERD
  ├─ 시스템 아키텍처
  ├─ API 명세서
  └─ Redis 설계 문서

테스트 및 운영 산출물
  ├─ 프로그램 사양서
  ├─ 단위 테스트 결과서
  ├─ 배포 전략 문서
  └─ 트러블슈팅 문서

발표 자료
  ├─ 발표 자료 PDF
  └─ 주요 기능별 시연 영상
```

| 구분 | 설명 |
| :--- | :--- |
| 프로젝트 문서 | 프로젝트 기획, 일정, 요구사항, 화면 설계를 정리한 문서 |
| 설계 산출물 | 시스템 구조, 데이터 구조, API 구조, Redis 설계를 정리한 문서 |
| 테스트 및 운영 산출물 | 기능 검증, 배포 전략, 운영 중 발생한 문제 해결 과정을 정리한 문서 |
| 발표 자료 | 최종 발표와 시연을 위한 자료 |

</details>

---

<details>
<summary><h2>2. 프로젝트 문서</h2></summary>

프로젝트 문서는 DnDn의 기획 배경, 요구사항, 개발 일정, 화면 흐름을 정리한 문서입니다.

| 문서 | 설명 | 링크 |
| :--- | :--- | :--- |
| 기획서 | 프로젝트 배경, 목표, 서비스 방향성, 주요 기능을 정리한 문서 | (https://docs.google.com/document/d/1sWc9Jkv1IJ1b2f6MWZsRkTO-FRbW_NpE/edit?usp=sharing&ouid=106232743371302790593&rtpof=true&sd=true) |
| WBS | 개발 일정, 담당 업무, 진행 계획을 정리한 문서 | (https://docs.google.com/spreadsheets/d/1zKD-VeyADUBgm0aWjMegf7iwteayjSAPxC_qzSimDQM/edit?usp=sharing) |
| 요구사항 명세서 | 기능 요구사항과 비기능 요구사항을 정리한 문서 | (https://docs.google.com/spreadsheets/d/1fuJQMvBLo1qCz4FHHyBuD-mh7SdobIo3/edit?usp=sharing&ouid=106232743371302790593&rtpof=true&sd=true)|
| 화면 설계서 | 주요 화면 흐름과 UI 구성을 정리한 문서 | (https://www.figma.com/design/3qUOzFW9Z5LsfDC3M57mxj/Untitled?t=AWaj1tmgtFtOj7Ns-1) |
| Figma | 프론트엔드 화면 설계와 사용자 시나리오를 정리한 화면 설계 자료 | (https://www.figma.com/design/3qUOzFW9Z5LsfDC3M57mxj/DnDn-%ED%99%94%EB%A9%B4-%EC%84%A4%EA%B3%84%EC%84%9C?node-id=0-1&p=f&t=3GcauKLqDw3TGEZ0-0)) |

### 작성 목적

- 프로젝트의 기획 의도와 문제 정의를 명확히 정리합니다.
- 팀원별 개발 범위와 일정 흐름을 관리합니다.
- 구현해야 할 기능과 화면 흐름을 사전에 정의합니다.
- 발표 및 문서 제출 시 프로젝트의 전체 방향성을 설명하는 기준 자료로 사용합니다.

</details>

---

<details>
<summary><h2>3. 설계 산출물</h2></summary>

설계 산출물은 DnDn의 데이터 구조, 시스템 구조, API 연동 방식, Redis 활용 기준을 정리한 문서입니다.

| 문서 | 설명 | 링크 |
| :--- | :--- | :--- |
| ERD | 주요 도메인 테이블과 관계 구조를 정리한 문서 | 준비 중 |
| 시스템 아키텍처 | 프론트엔드, 백엔드, DB, Redis, Kubernetes 구성도를 정리한 문서 | [System-Architecture](System-Architecture) |
| API 명세서 | 프론트엔드와 백엔드 간 요청/응답 구조를 정리한 문서 | 준비 중 |

### 작성 목적

- 기능별 데이터 흐름과 테이블 관계를 명확히 정리합니다.
- 프론트엔드와 백엔드 API 연동 기준을 문서화합니다.
- Redis 분산락과 캐시 사용 목적을 명확히 구분합니다.
- 배포 및 운영 환경에서 어떤 구성 요소가 어떻게 연결되는지 확인할 수 있도록 합니다.

</details>

---

<details>
<summary><h2>4. 테스트 및 운영 산출물</h2></summary>

테스트 및 운영 산출물은 기능별 동작 검증, 배포 전략, 문제 해결 과정을 정리한 문서입니다.

| 문서 | 설명 | 링크 |
| :--- | :--- | :--- |
| 프로그램 사양서 | 주요 기능별 동작 방식과 처리 흐름을 정리한 문서 | 준비 중 |
| 단위 테스트 결과서 | 기능별 테스트 결과와 검증 내용을 정리한 문서 | 준비 중 |
| 배포 전략 문서 | Jenkins, Docker, Kubernetes 기반 배포 흐름을 정리한 문서 | 준비 중 |
| 트러블슈팅 문서 | 개발 중 발생한 문제와 해결 과정을 정리한 문서 | [Troubleshooting](Troubleshooting) |

### 작성 목적

- 기능이 의도한 대로 동작하는지 검증합니다.
- 개발 중 발생한 문제와 해결 과정을 기록합니다.
- 배포 흐름과 운영 전략을 문서화합니다.
- 이후 유지보수 시 동일 문제를 빠르게 파악할 수 있도록 합니다.

</details>

---

<p align="center">
  <a href="Home">🏠 Wiki Home으로 돌아가기</a>
</p>