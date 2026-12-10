# PR #2 독립 AI 검토 결과

- 작성: 2026-12-11, drafted_by: ai_agent (검토 session. PR을 작성한 session과 다르며, 아무것도 고치지 않았다)
- 저장: 2026-12-11, Sun&Moon이 결과를 전달했고 PR 작성 session이 이 파일로 옮겼다. 내용은 고치지 않았다
- 대상: schware/AI-Native-Development-Rules PR #2, head b2f9243 (c591d8f + b2f9243), base main f8578d7
- 근거: 00.common §12.3, §12.4
- 독립성 제한 (검토 session이 밝힌 것): `docs/aind-entry-and-learning.md`는 이 검토 session이 Learning에서 쓴 정리 문서(0.1, 0.2)를 바탕으로 만들어졌다. 그 문서와 G·L 제안에 대한 판단은 독립 검토로 보기 어렵다.
- 반영 결과: `docs/aind-review-2026-12.md` 0.2절

## 요약

Blocking 1 / Warning 9 / Suggestion 8

## Blocking

- **B-1.** 확인받지 않은 AI 초안(session 인계 문서 규칙)이 00.common 본문(§4)에 공식 규칙으로 들어갔다. DECISION-LOG에는 같은 내용이 "미확인 draft"로 있다. 00.common §0은 본문의 공식 규칙만 실행 기준으로 삼고, DEC-019는 확인되지 않은 draft를 미결정으로 센다. merge는 결정마다 확인했다는 증거가 아니다. 해결: merge 전에 확인을 남기거나 §13 검토 중인 항목으로 옮긴다.

## Warning

- **W-1.** 옛 영역과 옛 유형 코드가 남아 있다: 04.decision §8.2 "문제, 가정, 근거, 기회, 비전", 예시 `JPS001-P003`(코드 P는 지웠다), 01.idea-space "공식 결정(→ 프로젝트의 07)". 자체 검토의 No Issue와 맞지 않는다.
- **W-2.** v0.8.0으로 옮길 때 기존 프로젝트 `CLAUDE.md`의 읽을 목록(`.framework/specification/07.decision/README.md`)이 깨진다. START.md 안내에 없다.
- **W-3.** v0.8.0 tag가 아직 없다. merge 뒤 tag를 만들기 전에 starter로 시작하면 실패한다.
- **W-4.** 보고서를 두는 곳이 `reports/`(00.common §6.8, §10.1)와 `03.evidence`(§6.8) 두 군데다.
- **W-5.** 아이디어 카드의 `growing`을 누가 바꾸는지 빠졌고, 상태 전환 표가 없다.
- **W-6.** Learning에 프로젝트 규칙을 거는지가 01.idea-space(Learning 저장소에 `.framework`)와 sunmoon §5.1("프로젝트 규칙은 걸지 않는다") 사이에서 정해지지 않았다.
- **W-7.** 05.execution이 작은 선택을 근거 수집 문서의 "정한 것" 표에 적게 하는데, 03.evidence는 선택을 근거가 아니라고 정의한다.
- **W-8.** Issue 크기 규칙(05.execution §3.2)도 DECISION-LOG의 미확인 draft인데 본문에 있다.
- **W-9.** public 저장소에 비공개 프로젝트의 세부가 있다: 영역 명세의 근거 줄, `docs/aind-entry-and-learning.md`의 로컬 경로와 비공개 저장소 내부 파일 경로. 비밀값, IP, 도메인, 포트 패턴은 없다.

## Suggestion

- S-1 "다른 규칙과의 관계" 표의 "지금" 칸이 이 PR이 한 일을 반영하지 못했다 (02, 03, 05).
- S-2 starter `area_specs`의 `idea_space` 키가 영역 이름과 다르고, 프로젝트 저장소에는 idea-space 기록이 없다.
- S-3 양식의 `drafted_by` 기본값이 `human`이다.
- S-4 가정이 `verified`, `invalidated`가 될 때 누가 바꿨는지 적는 칸이 없다.
- S-5 Moon의 Epic Issue를 누가 여는지 없다 (05 §3.3은 등록은 사람).
- S-6 01의 "GitHub Project 보드", "같은 작업 폴더"는 한 사람의 운영 방식이다. 예시로 내린다.
- S-7 `docs/aind-entry-and-learning.md` §10이 이미 정해진 것을 그대로 두고, 판 이력 순서가 뒤바뀌었다.
- S-8 `docs/collected-from-projects.md`에 옛 번호가 남아 있다. `specification/04.decision/.gitkeep`은 필요 없다.

## No Issue

비밀값·IP·도메인·포트·token 패턴 없음 / 04.decision은 이름과 참조 1줄만 바뀜 / 사람만 하는 상태 변경(02·03·04·05)이 00.common §5.2와 맞음 / 유형 코드 I, A, E, D가 명세와 맞음 / 03 `withdrawn`은 영역 생명주기로 맞음 / Spike 결과물 위치가 03을 따르게 바뀜 / 절 번호 참조 표본 15곳 정상 / START.md bash 복사 명령이 숨김 파일까지 복사함

## 자체 검토와 다르게 본 곳

- No Issue "옛 번호 없음"은 틀렸다 (W-1). No Issue "권한 표 일관"은 `growing`이 빠졌다 (W-5).
- B-3은 `CLAUDE.md` 경로를 빠뜨려 해결되지 않았다 (W-2).
- "미확인 draft 두 가지"는 이미 본문에 들어가 있어 Blocking으로 봤다 (B-1, W-8).
- 새로 찾은 것: W-3, W-4, W-6, W-7.

## 확인하지 못한 것

- project-starter v0.8.0으로 실제로 시작해 보지 않았다 (명령과 파일을 읽어서 판단).
- 절 번호 참조는 표본으로만 확인했다.
- `docs/aind-entry-and-learning.md` 8절의 수치는 다시 세지 않았다.
- aidev-soue002의 공개 범위는 조회되지 않았다.
- GitHub 화면 표시는 확인하지 않았다.
