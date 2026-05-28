# 🗂️ 프론트엔드 구조

DnDn Frontend는 Vue.js 기반 SPA로 구성되어 있으며, 사이드바 메뉴 구조와 실제 업무 영역에 맞춰 화면, 컴포넌트, API 호출 로직, 데이터 가공 로직을 분리했습니다.

프론트엔드 구조의 핵심은 **화면은 업무 단위로 분리하고, 반복 UI는 컴포넌트로 분리하며, API 호출과 데이터 가공 로직은 별도 파일로 관리하는 것**입니다.

---

<details open>
<summary><h2>1. 전체 폴더 구조</h2></summary>

```text
src
├─ api
│  ├─ index.js
│  ├─ weather.js
│  ├─ workOrder.js
│  └─ ...
│
├─ components
│  ├─ esg
│  ├─ weather
│  ├─ gate
│  └─ ...
│
├─ utils
│  ├─ esg
│  ├─ weatherControlMapper.js
│  └─ ...
│
├─ views
│  ├─ schedule
│  │  ├─ EsgDashboardView.vue
│  │  ├─ ScheduleChartView.vue
│  │  ├─ WorkPlanView.vue
│  │  ├─ WorkInstructionView.vue
│  │  ├─ DailyWorkReportView.vue
│  │  └─ AnalysisView.vue
│  │
│  ├─ deployment
│  │  ├─ WorkerManagementView.vue
│  │  ├─ WorkerProfileDetailView.vue
│  │  └─ StaffingBoardView.vue
│  │
│  ├─ siteInfo
│  │  ├─ WeatherControlView.vue
│  │  └─ HeavyEquipmentGateView.vue
│  │
│  ├─ document
│  │  ├─ FirstDocumentUpload.vue
│  │  └─ DocumentUploadView.vue
│  │
│  └─ system
│     ├─ LoginView.vue
│     ├─ AccountPasswordView.vue
│     ├─ SiteRegisterView.vue
│     └─ AccountListView.vue
│
└─ router
   └─ index.js
```

</details>

---

<details>
<summary><h2>2. views 구조</h2></summary>

`views`는 실제 라우팅되는 화면 단위의 Vue 파일을 관리하는 영역입니다.  
DnDn Frontend는 사이드바 메뉴 구조에 맞춰 `schedule`, `deployment`, `siteInfo`, `document`, `system`으로 화면을 분리했습니다.

| 폴더 | 역할 |
| :--- | :--- |
| `views/schedule` | ESG 대시보드, 전체 공정표, 공정계획, 작업지시, 공사일보, 공정 분석 등 일정 관리 화면 |
| `views/deployment` | 근무자 관리, 작업자 상세, 인력 배치 등 투입 관리 화면 |
| `views/siteInfo` | 기상 관제, 장비 입출차 등 현장 정보 관리 화면 |
| `views/document` | 문서 업로드 및 문서 관리 화면 |
| `views/system` | 로그인, 계정 관리, 현장 등록 등 시스템 관리 화면 |

### 구조 분리 기준

```text
사이드바 메뉴
  ↓
업무 영역별 views 분리
  ↓
각 화면에서 필요한 API / components / utils 조합
```

`views`는 화면 전체의 흐름과 상태를 관리하고, 세부 UI는 `components`, API 요청은 `api`, 데이터 변환은 `utils`에 맡기는 구조로 구성했습니다.

</details>

---

<details>
<summary><h2>3. components 구조</h2></summary>

`components`는 화면 안에서 반복적으로 사용되거나, 하나의 화면 안에서도 역할이 나뉘는 UI를 분리하는 영역입니다.

예를 들어 ESG 대시보드, 기상 관제, 장비 입출차 화면은 카드, 패널, 리스트, 도면 표시 영역처럼 여러 UI 요소가 조합되어 구성됩니다.  
이러한 UI를 컴포넌트로 분리하여 화면 코드가 지나치게 복잡해지지 않도록 구성했습니다.

```text
src/components
├─ esg
├─ weather
├─ gate
└─ ...
```

| 구분 | 역할 |
| :--- | :--- |
| `components/esg` | ESG 점수 카드, 작업구역 카드, 순위, 미션 등 ESG 대시보드 UI |
| `components/weather` | 기상 카드, 체크리스트, AI 위험 추천 등 기상 관제 UI |
| `components/gate` | 도면, 게이트, 장비 표시 등 장비 입출차 UI |

### 컴포넌트 분리 목적

- 화면 코드의 가독성 유지
- 반복 UI 재사용
- 기능별 UI 수정 범위 최소화
- 화면 로직과 표시 로직 분리

</details>

---

<details>
<summary><h2>4. api 구조</h2></summary>

`api`는 백엔드 API 요청 함수를 관리하는 영역입니다.  
화면 컴포넌트 안에서 직접 요청 경로를 작성하지 않고, API 파일에서 요청 함수를 분리해 사용합니다.

```text
src/api
├─ index.js
├─ weather.js
├─ workOrder.js
└─ ...
```

| 파일 | 역할 |
| :--- | :--- |
| `api/index.js` | 공통 axios 인스턴스 및 기본 API 설정 |
| `api/weather.js` | 기상 관제 관련 API 요청 |
| `api/workOrder.js` | 작업지시 및 작업지시 기반 장비 조회 API 요청 |

### API 분리 기준

```text
화면 컴포넌트
  ↓
api 함수 호출
  ↓
백엔드 API 요청
  ↓
응답 데이터 반환
  ↓
utils 또는 화면에서 표시용 데이터로 가공
```

이 구조를 통해 API 경로가 변경되거나 파라미터가 수정되어도, 화면 전체를 수정하지 않고 API 파일 중심으로 관리할 수 있습니다.

</details>

---

<details>
<summary><h2>5. utils 구조</h2></summary>

`utils`는 백엔드 응답 데이터를 화면에서 사용하기 좋은 형태로 변환하거나, 화면 표시용 계산 로직을 관리하는 영역입니다.

```text
src/utils
├─ weatherControlMapper.js
├─ esg
└─ ...
```

| 구분 | 역할 |
| :--- | :--- |
| `weatherControlMapper.js` | 기상 데이터, 작업지시, 장비 정보를 조합해 화면 표시용 위험 항목 생성 |
| `utils/esg` | ESG 대시보드 점수, 작업구역 카드, 순위, 미션 등 화면 데이터 생성 |

### utils 분리 이유

백엔드 응답을 화면에서 그대로 사용하면 화면 코드가 복잡해지고, 조건문과 가공 로직이 Vue 파일 안에 많이 섞이게 됩니다.

따라서 DnDn Frontend는 화면 표시용 데이터를 별도 유틸 함수로 가공하여, 화면 컴포넌트는 렌더링과 사용자 인터랙션에 집중할 수 있도록 구성했습니다.

```text
백엔드 응답 데이터
  ↓
utils에서 화면 표시용 데이터로 변환
  ↓
views/components에서 렌더링
```

</details>

---

<details>
<summary><h2>6. router 구조</h2></summary>

`router`는 사이드바 메뉴와 실제 화면 컴포넌트를 연결하는 라우팅 영역입니다.

```text
src/router
└─ index.js
```

라우터는 사용자가 선택한 메뉴에 따라 해당 `views` 화면으로 이동할 수 있도록 구성됩니다.

| 메뉴 영역 | 연결 화면 |
| :--- | :--- |
| 일정 관리 | ESG 대시보드, 전체 공정표, 공정계획, 작업지시, 공사일보, 공정 분석 |
| 투입 관리 | 근무자 관리, 인력 배치 |
| 현장 정보 | 기상 관제, 장비 입출차 |
| 문서 관리 | 문서 업로드 |
| 시스템 관리 | 로그인, 계정 관리, 현장 등록 |

</details>

---

<details>
<summary><h2>7. 화면 구성 흐름</h2></summary>

DnDn Frontend의 화면은 다음 흐름으로 구성됩니다.

```text
사용자 메뉴 선택
  ↓
router에서 화면 이동
  ↓
views에서 화면 상태 관리
  ↓
api에서 백엔드 데이터 요청
  ↓
utils에서 화면 표시용 데이터 가공
  ↓
components에서 UI 렌더링
```

예를 들어 기상 관제 화면은 다음과 같은 흐름으로 동작합니다.

```text
WeatherControlView.vue
  ↓
weather API / workOrder API 호출
  ↓
weatherControlMapper.js에서 데이터 가공
  ↓
기상 카드 / 체크리스트 / AI 위험 추천 UI 표시
```

장비 입출차 화면은 작업지시 기반 장비 데이터를 조회한 뒤, 게이트별 장비 투입 현황을 도면 위에 표시합니다.

```text
HeavyEquipmentGateView.vue
  ↓
workOrder API 호출
  ↓
게이트별 장비 데이터 집계
  ↓
도면 위 게이트 / 장비 현황 표시
```

</details>

---

<details>
<summary><h2>8. 구조 설계 의도</h2></summary>

DnDn Frontend는 기능이 많고 화면 간 연동이 많기 때문에, 단순히 화면 파일만 나누는 방식으로는 유지보수가 어려울 수 있습니다.

그래서 다음 기준으로 구조를 분리했습니다.

| 기준 | 설명 |
| :--- | :--- |
| 업무 영역 기준 화면 분리 | 사이드바 메뉴 구조에 맞춰 `views`를 분리 |
| 반복 UI 분리 | 카드, 패널, 리스트, 도면 등 반복되는 UI는 `components`로 분리 |
| API 요청 분리 | 백엔드 요청 경로와 파라미터는 `api`에서 관리 |
| 데이터 가공 분리 | 화면 표시용 변환 로직은 `utils`에서 관리 |
| 화면 흐름 유지 | 각 화면은 API 호출, 상태 관리, 컴포넌트 조합에 집중 |

이 구조를 통해 화면 수정, API 변경, 데이터 표시 방식 변경이 발생해도 수정 범위를 줄일 수 있도록 구성했습니다.

</details>

---

<p align="center">
  <a href="Home">🏠 Wiki Home으로 돌아가기</a>
</p>