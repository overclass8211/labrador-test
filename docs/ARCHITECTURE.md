# 아키텍처 설계서 — CRM Notification Service

> 대상 저장소: `labrador-test` / `labrador-sample`
> 목적: SCA(Software Composition Analysis) · SBOM · 라이선스 컴플라이언스 분석 대상 데모 서비스
> 문서 버전: 1.0 (2026-08-30)

---

## 1. 시스템 개요

CRM 이벤트를 받아 외부 채널(webhook)로 알림을 발송하는 마이크로서비스와,
일일 통계를 집계해 리포트를 전송하는 Python 배치로 구성된 **멀티 에코시스템**
(npm + PyPI) 프로젝트다. 멀티 에코시스템 구성 자체가 SBOM 통합 인벤토리 검증의
핵심 시나리오이므로 아키텍처상 두 런타임을 의도적으로 분리 유지한다.

| 항목 | 값 |
|---|---|
| 서비스명 | `crm-notification-service` |
| 버전 | 1.2.0 |
| 런타임 | Node.js (Express 4.16.0) + Python 3 (배치) |
| 배포 단위 | 단일 프로세스 API 서버 + 독립 실행 배치 스크립트 |
| 선언 라이선스 | MIT (`LICENSE`) |
| 진입점 | `src/app.js` → `npm start` |

---

## 2. 컴포넌트 구성도

```
┌──────────────────────────────────────────────────────────────┐
│                        CRM 상위 시스템                        │
└───────────────┬──────────────────────────────────────────────┘
                │ POST /api/notify
                ▼
┌──────────────────────────────────────────────────────────────┐
│  Notification API (Node.js / Express)                        │
│                                                              │
│   src/app.js            애플리케이션 부트스트랩               │
│    ├ express.json()     요청 본문 파싱                        │
│    ├ config = _.merge() 기본값 + 환경변수 병합 (lodash)       │
│    ├ GET  /health       헬스체크                              │
│    └ USE  /api/notify → src/routes/notify.js                 │
│                                                              │
│   src/routes/notify.js  알림 발송 라우트                      │
│    ├ jwt.sign()         채널 토큰 발급 (jsonwebtoken)         │
│    ├ debounceLite()     발송 디바운스 (벤더링 유틸)           │
│    └ axios.post()       외부 webhook 호출                     │
│                                                              │
│   src/utils/vendored_debounce.js   복사·수정된 OSS 유틸       │
│   vendor/matrix_util.c             벤더링 C 컴포넌트(GPL-3.0) │
└───────────────┬──────────────────────────────────────────────┘
                │ HTTP(S)
                ▼
        외부 Webhook 엔드포인트 (Slack / Teams / 사내 시스템)

┌──────────────────────────────────────────────────────────────┐
│  Report Batch (Python)                                       │
│   scripts/report_batch.py                                    │
│    ├ load_config()  config.yaml 로드 (PyYAML)                │
│    └ push_report()  통계 POST 전송 (requests)                │
└──────────────────────────────────────────────────────────────┘
```

---

## 3. 레이어 및 책임 경계

| 레이어 | 파일 | 책임 | 금지 사항 |
|---|---|---|---|
| 부트스트랩 | `src/app.js` | 앱 생성, 미들웨어 등록, 설정 병합, 리스닝 | 비즈니스 로직 포함 금지 |
| 라우팅 | `src/routes/*.js` | 요청 검증, 응답 형식 결정 | 외부 I/O 직접 호출 지양(어댑터 경유 권장) |
| 유틸리티 | `src/utils/*.js` | 순수 함수 · 상태 없는 헬퍼 | 네트워크/파일 I/O 금지 |
| 벤더링 | `vendor/**` | 외부 출처 코드 원형 보관 | 프로젝트 코드가 직접 링크·빌드 금지(§6 참조) |
| 배치 | `scripts/*.py` | 오프라인 집계·리포트 | API 서버와 코드 공유 금지(런타임 분리 유지) |

**의존 방향 규칙**: `app.js → routes → utils` 단방향. 역방향 참조(`utils`가 `routes`를
import)는 금지한다. `scripts/`(Python)와 `src/`(Node)는 코드 의존이 없고 **데이터
계약(JSON payload)** 으로만 연결된다.

---

## 4. 핵심 데이터 흐름 — `POST /api/notify`

```
1. 클라이언트 요청
   { channel, message, webhookUrl }
2. jwt.sign({ ch: channel }, secret, { expiresIn: '5m' })   → 채널 토큰 발급
3. debounceLite(fn, 200)                                     → 200ms 디바운스 래핑
4. axios.post(webhookUrl, { message, auth: token })          → 외부 발송
5. 즉시 { queued: true } 응답 (fire-and-forget)
```

### 4.1 현재 설계의 구조적 한계 (개선 대상)

| # | 위치 | 문제 | 영향 | 권고 설계 |
|---|---|---|---|---|
| A-1 | `notify.js` | `req.body.webhookUrl`을 검증 없이 그대로 호출 | **SSRF** — 내부망·메타데이터 엔드포인트 호출 가능 | 채널ID → 서버측 URL 매핑 테이블 조회 방식으로 전환. 사용자 입력 URL 직접 수용 금지 |
| A-2 | `notify.js` | JWT 서명키 `'demo-secret'` 하드코딩 | 토큰 위조 | `process.env.JWT_SECRET` 주입, 부팅 시 미설정이면 기동 실패 |
| A-3 | `notify.js` | 디바운스된 발송의 성공/실패를 응답에 반영 못함 | 유실 무시 (`queued:true` 항상 응답) | 큐(예: Redis Stream) 도입 후 발송 상태 추적, 실패 재시도·DLQ |
| A-4 | `notify.js` | 요청마다 `debounceLite`를 새로 생성 | 디바운스가 실제로 동작하지 않음(요청 간 상태 공유 없음) | 채널 키 기준 모듈 스코프 디바운서 맵 유지 또는 큐 레벨 코얼레싱 |
| A-5 | `app.js` | `_.merge`에 사용자 제어 가능 객체가 들어갈 경우 위험 | lodash 4.17.15 prototype pollution 계열 | lodash 업그레이드 + 설정 병합은 명시적 필드 대입으로 대체 |
| A-6 | `app.js` | `process.env.PORT`가 문자열/undefined인 채 병합 | 설정 타입 불안정 | 설정 스키마 검증(zod/joi) 후 주입 |
| A-7 | `report_batch.py` | `yaml.FullLoader` 사용 | 신뢰 불가 YAML에서 역직렬화 위험 | `yaml.safe_load()` 로 전면 교체 |
| A-8 | `report_batch.py` | `config.yaml` 상대경로 하드코딩, 예외 처리 없음 | 배치 무중단 실패 | 경로 인자화 + 실패 시 종료코드·로그 정의 |

---

## 5. 의존성 아키텍처 (SBOM 관점)

### 5.1 npm 런타임 의존성

| 컴포넌트 | 현재 | 용도 | 위험 카테고리 |
|---|---|---|---|
| express | 4.16.0 | HTTP 서버 | 구버전 |
| lodash | 4.17.15 | 설정 병합 | Prototype pollution 계열 |
| axios | 0.21.0 | webhook 호출 | SSRF/리다이렉트 처리 계열 |
| minimist | 1.2.0 | 인자 파싱 | Prototype pollution 계열 |
| node-fetch | 2.6.0 | HTTP | 정보 노출 계열 |
| jsonwebtoken | 8.5.0 | 토큰 발급 | 검증 우회 계열 |
| moment | 2.24.0 | 날짜 | ReDoS 계열 · 유지보수 종료(권장 대체: day.js / Temporal) |
| mysql2 | 2.1.0 | DB 드라이버 | 구버전 |
| mocha (dev) | 6.2.0 | 테스트 | dev 전용 |

### 5.2 PyPI 의존성

| 컴포넌트 | 현재 | 위험 카테고리 |
|---|---|---|
| requests | 2.19.1 | 구버전 · 인증정보 유출 계열 |
| PyYAML | 5.3.1 | `FullLoader` 역직렬화 계열 |
| urllib3 | 1.24.1 | 인증서/리다이렉트 처리 계열 |
| Jinja2 | 2.10.1 | 샌드박스 우회 계열 |

> **주의**: 위 표의 "위험 카테고리"는 버전 기반 정성 분류다. 확정 CVE ID·CVSS 점수·
> 수정 버전은 반드시 SCA 도구 스캔 결과를 1차 근거로 삼는다. 문서 값을 근거로
> 취약점 유무를 단정하지 않는다.

### 5.3 무결성 요건
- `package-lock.json` / `requirements.lock` (pip-compile 산출물)을 **저장소에 커밋**한다.
  현재 저장소에는 락파일이 없어 SBOM의 전이 의존성(transitive) 정확도가 떨어진다.
  이는 최우선 개선 항목이다.
- CI에서 `npm ci`(락파일 필수)만 사용하고 `npm install`은 금지한다.

---

## 6. 라이선스 아키텍처

```
프로젝트 선언 라이선스 : MIT (LICENSE)
        │
        └── vendor/matrix_util.c  ── 헤더: GNU GPL-3.0-or-later   ⚠ 충돌
```

- **충돌 성격**: GPL-3.0은 파생 저작물 전체에 동일 조건 배포를 요구하는 카피레프트다.
  MIT로 배포되는 산출물에 GPL-3.0 소스를 링크·포함하면 배포 조건이 상충한다.
- **아키텍처 결정(권고)**: 셋 중 하나를 명시적으로 선택하고 ADR로 기록한다.
  1. `vendor/matrix_util.c` 제거 후 허용 라이선스 구현으로 대체 (권장 — MIT 유지)
  2. 별도 프로세스로 분리하고 프로세스 경계(IPC/CLI)로만 호출 (해석 여지 있음, 법무 검토 필수)
  3. 프로젝트 전체를 GPL-3.0으로 재라이선스 (배포 정책 전면 재검토 필요)
- **`src/utils/vendored_debounce.js`**: 외부 OSS 구현을 복사·수정한 코드로 출처 표기가
  불완전하다. 원 프로젝트명·버전·원본 라이선스 전문·수정 내역을 파일 헤더와
  `THIRD_PARTY_NOTICES.md`에 기재해야 한다(§ 개발지침 5장).

---

## 7. 아키텍처 결정 기록 (ADR) 요약

| ID | 결정 | 상태 | 근거 |
|---|---|---|---|
| ADR-001 | Node(API)와 Python(배치) 런타임을 분리 유지 | 채택 | 멀티 에코시스템 SBOM 검증 시나리오 유지 |
| ADR-002 | 외부 호출은 어댑터 계층으로 격리 | 제안 | A-1 SSRF 대응, 테스트 대역 주입 용이 |
| ADR-003 | 락파일 커밋 + `npm ci` 강제 | 제안 | SBOM 전이 의존성 정확도 확보 |
| ADR-004 | GPL 벤더링 파일 제거로 MIT 유지 | 제안 | 라이선스 충돌 해소 최소 비용 경로 |
| ADR-005 | 시크릿 전량 환경변수화, 부팅 시 검증 | 제안 | A-2 하드코딩 제거 |

새 ADR은 `docs/adr/NNN-제목.md`에 **결정 · 배경 · 대안 · 결과** 4단 구조로 추가한다.

---

## 8. 목표 아키텍처 (To-Be)

```
routes/notify.js
   └─ 입력 검증(schema) ─→ channelRegistry.resolve(channelId) ─→ 서버측 URL
                                     │
                          notifier/webhookAdapter.js  (재시도·타임아웃·allowlist)
                                     │
                              outbox queue (재시도·DLQ)
```

전환 순서: ① 입력 검증 도입 → ② 채널 레지스트리로 URL 결정권 이전 →
③ 어댑터 추출 → ④ 큐/아웃박스 도입. 각 단계는 독립 배포 가능하도록 쪼갠다.
