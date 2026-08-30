# 개발 지침 — CRM Notification Service

> 대상 저장소: `labrador-test` / `labrador-sample`
> 적용 범위: `src/**`, `scripts/**`, `vendor/**`, 의존성 매니페스트 전체
> 문서 버전: 1.0 (2026-08-30)

이 문서는 **강제 규칙(MUST)** 과 **권고(SHOULD)** 를 구분해 기술한다.
MUST 위반은 리뷰에서 머지 차단 사유다.

---

## 1. 프로젝트 원칙

1. 이 저장소는 SCA/SBOM/라이선스 분석 도구 검증을 목적으로 한다. **의도된 취약 요소는
   무단 삭제하지 않는다.** 수정이 필요하면 "분석 시나리오 유지"와 "코드 개선" 중
   무엇을 택할지 PR 설명에 명시한다.
2. 데모 코드라도 **자격증명·실제 엔드포인트·고객 데이터는 절대 커밋하지 않는다.**
3. 모든 변경은 근거를 남긴다. 추측으로 "취약하다/안전하다"를 단정하지 않고
   스캐너 출력·공식 어드바이저리를 인용한다.

---

## 2. 브랜치 · 커밋 · PR

### 2.1 브랜치
- `main`: 항상 배포 가능 상태. 직접 푸시 금지(MUST).
- 작업 브랜치: `feat/`, `fix/`, `chore/`, `docs/`, `sec/` 접두어 + 케밥케이스
  - 예: `sec/notify-ssrf-allowlist`, `chore/lockfile-commit`

### 2.2 커밋 메시지 (Conventional Commits, MUST)
```
<type>(<scope>): <요약 50자 이내>

<본문 — 무엇을 왜 바꿨는지. 어떻게는 코드가 말한다.>

Refs: #<이슈번호>
```
- type: `feat` | `fix` | `sec` | `chore` | `docs` | `refactor` | `test` | `build`
- scope 예: `notify`, `app`, `batch`, `deps`, `vendor`, `license`
- 의존성 업그레이드 커밋에는 **버전 전/후와 해소되는 어드바이저리 ID**를 본문에 적는다.

### 2.3 PR 체크리스트 (MUST)
- [ ] 변경 목적과 영향 범위를 3줄 이내로 요약했는가
- [ ] 의존성 변경 시 락파일을 함께 커밋했는가
- [ ] 새 서드파티 코드/라이브러리 추가 시 라이선스를 §5에 따라 기록했는가
- [ ] 시크릿·토큰·실제 URL이 diff에 없는가
- [ ] SCA 스캔을 재실행하고 신규 심각(High/Critical) 항목이 없음을 확인했는가
- [ ] 관련 문서(`docs/ARCHITECTURE.md`, ADR)를 갱신했는가

---

## 3. 코딩 규칙

### 3.1 JavaScript / Node (`src/**`)
- **MUST** 모듈 시스템은 CommonJS로 통일한다(`require`). 혼용 금지.
- **MUST** 라우트 핸들러의 `async` 예외를 삼키지 않는다. `try/catch` + `next(err)`
  또는 공통 에러 미들웨어를 사용한다. 현재 `src/routes/notify.js`의 `axios.post`는
  디바운스 콜백 내부에서 실행되어 예외가 유실되므로 개선 대상이다.
- **MUST** 사용자 입력을 그대로 외부 요청 대상(URL, 호스트, 경로)으로 사용하지 않는다.
  채널 식별자 → 서버측 매핑으로 해석한다.
- **MUST** 시크릿은 코드에 두지 않는다. `process.env`로 주입하고, 부팅 시 필수값
  누락이면 즉시 종료한다.
  ```js
  // 금지
  jwt.sign(payload, 'demo-secret', { expiresIn: '5m' });
  // 권장
  const { JWT_SECRET } = process.env;
  if (!JWT_SECRET) throw new Error('JWT_SECRET is required');
  jwt.sign(payload, JWT_SECRET, { expiresIn: '5m', algorithm: 'HS256' });
  ```
- **MUST** `jwt.verify` 시 `algorithms` 를 명시한다(알고리즘 혼동 공격 방지).
- **SHOULD** 사용자 제어 객체를 `_.merge` / `Object.assign` 대상에 넣지 않는다.
  설정은 명시적 필드 대입 + 스키마 검증(zod 등)으로 구성한다.
- **SHOULD** 외부 HTTP 호출에는 타임아웃·재시도 상한·리다이렉트 제한을 항상 지정한다.
  ```js
  axios.post(url, body, { timeout: 5000, maxRedirects: 0 });
  ```
- **SHOULD** 상태를 갖는 헬퍼(디바운스·캐시)는 요청 핸들러 내부가 아니라 모듈 스코프에
  생성한다. 요청마다 새로 만들면 디바운스가 무효가 된다.
- 네이밍: 함수·변수 `camelCase`, 상수 `UPPER_SNAKE`, 파일 `kebab-case` 또는 기존 관례 유지.
- 들여쓰기 2칸, 세미콜론 사용, 문자열은 작은따옴표 — 기존 코드 스타일을 따른다.

### 3.2 Python (`scripts/**`)
- **MUST** YAML 로드는 `yaml.safe_load()` 만 사용한다. `FullLoader`/`UnsafeLoader` 금지.
  ```python
  # 금지
  yaml.load(f, Loader=yaml.FullLoader)
  # 권장
  yaml.safe_load(f)
  ```
- **MUST** 모든 네트워크 호출에 `timeout` 을 지정한다(현재 `push_report`는 준수 중).
- **MUST** 배치는 실패 시 0이 아닌 종료코드를 반환하고 실패 원인을 stderr에 남긴다.
- **SHOULD** 설정 파일 경로는 인자/환경변수로 받는다. 상대경로 하드코딩 금지.
- **SHOULD** PEP 8 준수, 타입 힌트 유지, 포매터는 `black`, 린터는 `ruff` 기준.

### 3.3 공통
- 로그에 토큰·시크릿·webhook URL 전문을 남기지 않는다(MUST).
- 주석은 "왜"를 설명한다. 코드가 말하는 "무엇"을 반복하지 않는다.
- 죽은 코드·주석 처리된 코드는 커밋하지 않는다. 이력은 git이 보관한다.

---

## 4. 의존성 관리 (SCA 핵심)

1. **MUST** 락파일(`package-lock.json`, pip 잠금 산출물)을 저장소에 커밋한다.
   락파일이 없으면 SBOM의 전이 의존성이 부정확해져 분석 자체가 무의미해진다.
2. **MUST** CI 설치는 `npm ci`, `pip install -r requirements.txt --require-hashes`(가능 시)만
   사용한다. `npm install`로 락파일을 흔들지 않는다.
3. **MUST** 신규 의존성 추가 시 PR에 다음을 적는다: 목적 · 대안 검토 · 라이선스 · 유지보수
   활성도(최근 릴리스, 이슈 응답).
4. **SHOULD** 업그레이드는 **보안 패치 → 마이너 → 메이저** 순으로 분리 PR로 진행한다.
   메이저 업그레이드는 단독 PR로만 처리한다.
5. **SHOULD** 유지보수 종료 라이브러리는 교체 계획을 이슈로 등록한다(예: `moment` → `day.js`).
6. 버전 표기: npm은 정확한 버전 고정(현재 관례 유지), Python은 `==` 고정.

### 4.1 취약점 대응 SLA (권고 기준)
| 심각도 | 조치 기한 | 처리 |
|---|---|---|
| Critical | 24시간 내 착수 / 3영업일 내 배포 | 즉시 패치 또는 임시 완화 |
| High | 7일 내 | 패치 PR |
| Medium | 30일 내 | 정기 업그레이드에 포함 |
| Low | 다음 분기 | 백로그 |

**예외 승인(Exception)**: 즉시 조치가 불가능하면 `docs/security-exceptions.md`에
대상 컴포넌트 · 어드바이저리 ID · 미조치 사유 · 완화 조치 · 재검토 일자를 기록하고
보안 담당자 승인을 받는다. 무기한 예외는 금지한다.

---

## 5. 서드파티 코드 · 라이선스 규칙

1. **MUST** 프로젝트 배포 라이선스는 MIT다. MIT와 상충하는 강한 카피레프트
   (GPL-2.0/3.0, AGPL 등) 코드는 배포 산출물에 포함하지 않는다.
   현재 `vendor/matrix_util.c`(GPL-3.0)가 위반 상태이며 `docs/ARCHITECTURE.md` §6의
   ADR-004에 따라 처리한다.
2. **MUST** 외부 코드를 복사(vendoring)할 때 파일 상단에 다음을 기재한다.
   ```
   Source: <원 프로젝트명> <버전 또는 커밋 해시>
   URL:    <원본 링크>
   License: <SPDX 식별자>  (원문은 vendor/licenses/<name>.txt 에 보관)
   Modifications: <수정 요약>
   ```
   `src/utils/vendored_debounce.js`는 현재 이 요건을 충족하지 않으므로 보완 대상이다.
3. **MUST** 신규 서드파티 코드는 `THIRD_PARTY_NOTICES.md`에 목록화한다.
4. **SHOULD** 라이선스 판단이 애매하면 코드에 반영하기 전 법무/오픈소스 담당에게 확인한다.
   문서나 모델의 추정으로 결론내지 않는다.

### 5.1 허용/금지 라이선스 정책
| 구분 | 라이선스 | 조치 |
|---|---|---|
| 허용 | MIT, BSD-2/3-Clause, Apache-2.0, ISC | 자유 사용(고지 의무 준수) |
| 조건부 | MPL-2.0, LGPL | 파일 단위 격리·동적 링크 확인 후 사용, 사전 승인 필요 |
| 금지 | GPL-2.0/3.0, AGPL-3.0, SSPL, 상용 독점 | 배포 산출물 포함 금지 |
| 불명 | 라이선스 파일 없음 | 사용 금지(권리 확인 전까지) |

---

## 6. 보안 개발 기준

- 입력 검증은 **경계에서** 수행한다(라우트 진입 시점). 스키마 미통과 요청은 400 반환.
- SSRF 방어: 목적지 URL은 allowlist(호스트·스킴·포트)로 제한하고, 사설 대역
  (`127.0.0.0/8`, `10/8`, `172.16/12`, `192.168/16`, `169.254/16`, `::1`)을 차단한다.
  DNS 리바인딩 대비로 리다이렉트를 비활성화한다.
- 인증 토큰은 최소 수명(`expiresIn`)과 명시적 알고리즘을 사용한다.
- 에러 응답에 스택트레이스·내부 경로·의존성 버전을 노출하지 않는다.
- 시크릿 스캐닝을 커밋 훅 또는 CI에 배치한다.

---

## 7. 테스트 · 품질 게이트

| 게이트 | 도구 | 실패 시 |
|---|---|---|
| 유닛 테스트 | mocha (`src/**`) / pytest (`scripts/**`) | 머지 차단 |
| 린트·포맷 | eslint + prettier / ruff + black | 머지 차단 |
| SCA 취약점 | SCA 스캐너 | High 이상 신규 발생 시 차단 |
| SBOM 생성 | CycloneDX (npm/pip 각각 → 병합) | 생성 실패 시 차단 |
| 라이선스 정책 | 라이선스 스캐너 | 금지 라이선스 검출 시 차단 |
| 시크릿 스캔 | gitleaks 등 | 검출 시 차단 |

- 신규 로직에는 테스트를 함께 추가한다(MUST). 특히 입력 검증·URL allowlist·
  토큰 만료 경계는 테스트 필수.
- 외부 HTTP 호출은 테스트 대역(nock/responses)으로 대체한다. 실제 네트워크 호출 금지.

---

## 8. 로컬 개발 절차

```bash
# Node API
npm ci                 # 락파일 커밋 후 사용 (현재는 npm install)
JWT_SECRET=dev-only PORT=3000 npm start
curl -s localhost:3000/health

# Python 배치
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python scripts/report_batch.py

# 분석
# SBOM: CycloneDX npm/pip 각각 생성 후 병합
# SCA/라이선스: 사내 스캐너 정책 프로파일로 실행
```

`.env` 는 커밋하지 않는다. `.env.example` 에 키 이름만 남긴다.

---

## 9. 문서화 규칙

- 아키텍처에 영향을 주는 결정은 `docs/adr/NNN-제목.md` 에 ADR로 남긴다(결정·배경·대안·결과).
- `docs/ARCHITECTURE.md` 의 컴포넌트 표·의존성 표는 매니페스트 변경 시 같은 PR에서 갱신한다.
- README는 "이 프로젝트가 무엇이고 어떻게 실행하는가"까지만 담고, 상세는 `docs/`로 링크한다.
