# 프로젝트 문서 인덱스

| 문서 | 내용 | 주 독자 |
|---|---|---|
| [ARCHITECTURE.md](./ARCHITECTURE.md) | 시스템 구성도, 레이어 책임, 데이터 흐름, 구조적 한계(A-1~A-8), 의존성·라이선스 아키텍처, ADR | 설계자·리뷰어 |
| [DEVELOPMENT_GUIDELINES.md](./DEVELOPMENT_GUIDELINES.md) | 브랜치/커밋/PR 규칙, 코딩 규칙(JS·Python), 의존성 관리와 SLA, 라이선스 정책, 품질 게이트 | 전체 개발자 |
| [PROMPTING.md](./PROMPTING.md) | AI 어시스턴트 프롬프트 표준: 5원칙, 공통 프리앰블, 작업 유형별 템플릿 7종, 안티패턴, 검증 체크리스트 | 전체 개발자 |
| [../CLAUDE.md](../CLAUDE.md) | 저장소 상주 컨텍스트(어시스턴트가 매 세션 자동 참조) | 도구 설정 |

## 읽는 순서
1. `CLAUDE.md` — 이 저장소가 무엇이고 무엇을 건드리면 안 되는지
2. `ARCHITECTURE.md` §1~4 — 시스템 구조와 개선 대상 목록
3. `DEVELOPMENT_GUIDELINES.md` §2~5 — 실제 작업 규칙
4. `PROMPTING.md` §2~3 — 작업 시작 시 쓸 프롬프트 템플릿

## 문서 갱신 규칙
- 매니페스트(`package.json`, `requirements.txt`) 변경 시 `ARCHITECTURE.md` §5 표를 같은 PR에서 갱신
- 아키텍처 영향 결정은 `docs/adr/NNN-제목.md` 로 ADR 추가
