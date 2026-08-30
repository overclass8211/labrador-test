# CLAUDE.md

## 프로젝트
CRM 알림 마이크로서비스(`crm-notification-service`). SCA/SBOM/라이선스 분석 도구
검증용 데모 저장소. Node.js/Express(`src/**`) + Python 배치(`scripts/**`).
선언 라이선스 MIT.

## 반드시 지킬 것
- `docs/DEVELOPMENT_GUIDELINES.md` 의 MUST 규칙을 따른다.
- 구버전 의존성·SSRF·하드코딩 시크릿·GPL 벤더링 파일(`vendor/matrix_util.c`)은
  분석 시나리오를 위해 **의도적으로** 배치된 것이다. 임의로 제거하지 말고 먼저 확인한다.
- 취약점 존재 여부를 추정으로 단정하지 않는다. 근거는 스캐너 출력 또는 공식 어드바이저리.
- 시크릿·실제 엔드포인트를 코드나 문서에 넣지 않는다.
- 의존성 변경 시 락파일을 함께 갱신한다.

## 문서
- 아키텍처: `docs/ARCHITECTURE.md`
- 개발 지침: `docs/DEVELOPMENT_GUIDELINES.md`
- 프롬프팅 가이드: `docs/PROMPTING.md`

## 명령
- 기동: `JWT_SECRET=dev-only npm start` → http://localhost:3000/health
- 배치: `python scripts/report_batch.py`

## 스타일
CommonJS, 2칸 들여쓰기, 세미콜론 사용, 작은따옴표. Python은 black + ruff, 타입 힌트 유지.
