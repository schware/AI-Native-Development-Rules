# Assumptions Specification 초안

- 상태: 초안 (후보). 아직 기준 버전으로 확정되지 않았다.
- 작성: 2026-12-11, drafted_by: ai_agent (Sun&Moon과의 대화를 바탕으로 정리)
- 근거: 00.common §6.7 "확인하지 않은 내용은 가정으로 표시한다", Moon Assumption List(`docs/methodology/version-moon.md` §11), SunMoon 원칙 1의 "보고할 가정"·원칙 3(`docs/methodology/sunmoon.md`), 프로젝트의 확인 목록(STDS001 `docs/verification-todo.md`, KEDP001 `docs/TODO.md`), TKIK001 결정 기록의 "가정" 표시
- 방향 (Sun&Moon, 2026-12-11): 03.evidence와 같다. **문서 안에서는 ID 없이 표시하고, 정리해서 기록으로 만들 때 ID가 생긴다.**

---

## 1. 목적

이 명세는 **아직 확인하지 않은 채 일을 진행하고 있는 것**을 드러내고, 확인될 때까지 추적하는 방법을 정한다.

AI Agent는 빈칸을 추측으로 채운다. 사람도 바빠서 확인을 미룬다. 둘 다 그 자체로 잘못은 아니다. 문제는 확인하지 않았다는 사실이 사라지는 것이다. 이 명세는 그 사실이 사라지지 않게 한다.

---

## 2. 가정의 정의

가정은 **확인하지 않았지만 참이라고 두고 진행하는 내용**이다.

| 가정인 것 | 가정이 아닌 것 (가는 곳) |
|---|---|
| 확인하지 않은 동작, 환경, 외부 시스템의 성질 | 실제로 확인한 결과 → `03.evidence` |
| 결과에 영향을 주지만 아직 결정 기록이 없는 해석 | 사람이 고른 선택 → `04.decision` |
| 근거 없이 정한 값 (보관 기간, 한도, 숫자) | 할 일 → `05.execution` |
| 나중에 확인하기로 미룬 것 | 단순한 질문 (답을 받으면 끝나는 것) |

---

## 3. 두 단계: 표시와 기록

```text
표시 (ID 없음)                            기록 (ID 있음)
문서·Issue·결정 안의 "가정" 표시   ──정리──→  records/02.assumptions/
확인 목록 (docs/verification-todo.md 등)       TKIK001-A001.md
```

### 3.1 표시

- 문서, Issue, 결정 기록, PR 보고 안에서 확인하지 않은 내용에 **"가정"**이라고 붙인다 (00.common §6.7).
- 여러 개를 한곳에 모으고 싶으면 확인 목록 문서를 둔다 (예: `docs/verification-todo.md`). 이 문서는 공식 기록이 아니다 (00.common §6.8 `docs/`).
- AI Agent는 자기가 세운 가정을 반드시 표시한다. PR 보고의 "AI가 스스로 정한 가정" 칸이 이것이다 (methodology README §3.2).
- 요청의 빈칸을 드러내는 표(Moon의 Assumption List: 칸마다 "요청 / 가정 / 빈칸")도 표시에 해당한다.

### 3.2 가정 기록

- **위치:** `records/02.assumptions/`
- **ID:** `<project_id>-A<일련번호>` (00.common §7.2). 파일 이름은 ID와 같다. 정리해서 기록으로 만들 때(`open`) 붙인다.
- **언제 만드나:** 표시된 가정 중 다음에 해당하는 것을 정리할 때 만든다.
  - 결정이 그 가정에 기대고 있다
  - 틀리면 피해가 크다 (데이터, 보안, 운영, 외부 계약)
  - 확인하지 않고 그대로 받아들이기로 했다 (위험 수용)
  - 오래 남아 다시 찾아야 한다
- 결과에 영향이 없거나 바로 확인되는 가정은 기록으로 만들지 않는다. 표시로 충분하다.

---

## 4. 가정 기록의 구조

### 4.1 YAML 예시

```yaml
---
id: STDS001-A001
title: "데스크톱 log는 30일 보관하면 충분하다"
status: open
impact: medium
check_by: "2026-12-31"
how_to_check: "실제 장애 조사에서 30일보다 오래된 log가 필요했던 적이 있는지 본다"
decisions: []
evidence: []
created_at: "2026-12-11"
drafted_by: ai_agent
issues: []
---
```

### 4.2 필드

| 필드 | 필수 | 뜻 |
|---|---|---|
| `id`, `title`, `status`, `created_at`, `drafted_by`, `issues` | 필수 | 00.common §6.5 공통 필드 |
| `impact` | 필수 | 틀리면 피해: `low`, `medium`, `high` |
| `how_to_check` | 필수 | 어떻게 확인할 것인가. 확인할 방법이 없으면 "확인할 방법 없음"과 이유 |
| `check_by` | 선택 | 언제까지 확인할 것인가. 날짜 또는 조건 |
| `decisions` | 선택 | 이 가정에 기대는 결정 ID |
| `evidence` | 선택 | 확인했거나 뒤집은 근거 ID (03) |
| `accepted_by`, `accepted_at` | `accepted`일 때 | 받아들이기로 한 사람과 날짜. 사람만 적는다 |
| `checked_by`, `checked_at` | `verified`, `invalidated`일 때 | 확인 결과로 상태를 바꾼 사람과 날짜. 사람만 적는다 |

### 4.3 본문

```markdown
# 가정 제목

## 무엇을 가정하나
확인하지 않고 참이라고 두는 내용 한 문장.

## 왜 지금 확인하지 않나
확인할 수 없거나, 미루는 이유.

## 틀리면
무엇이 잘못되는가.

## 확인 방법과 결과
어떻게 확인할 것인가. 확인했으면 결과와 근거 ID.
```

- 제목은 가정 내용을 그대로 한 문장으로 쓴다.

---

## 5. 상태

| 상태 | 뜻 |
|---|---|
| `open` | 아직 확인하지 않았다 |
| `verified` | 확인했고 맞았다. 근거(03)를 `evidence`에 적는다 |
| `invalidated` | 확인했고 틀렸다. 근거를 적고, 기대던 결정을 다시 본다 |
| `accepted` | 확인하지 않고 그대로 받아들이기로 사람이 정했다 (위험 수용) |

```text
open → verified
open → invalidated
open → accepted
accepted → verified
accepted → invalidated
```

- 가정이 `invalidated`가 되면, `decisions`에 적힌 결정을 다시 볼지 사람에게 보고한다. 결정을 바꾸는 것은 04.decision의 절차를 따른다.
- 기록 파일은 지우지 않는다.

---

## 6. 사람과 AI Agent의 권한

| | AI Agent | 사람 |
|---|---|---|
| 문서에 "가정" 표시 | **반드시 한다** | 한다 |
| 가정 기록 만들기 (`open`, ID 부여) | 한다 | 한다 |
| `verified`, `invalidated`로 바꾸기 | 근거를 붙여 제안한다. 바꾸는 것은 사람 | 한다 |
| `accepted`로 바꾸기 (위험 수용) | **하지 않는다** (00.common §5.2) | 한다 |
| 가정을 사실처럼 적기 | **하지 않는다** | 하지 않는다 |

---

## 7. 다른 기록과의 연결

- **결정 → 가정:** 결정 기록의 "근거와 참고자료" 또는 "미해결 질문"에 가정 ID를 적는다.
- **가정 → 근거:** 확인한 결과는 근거(03)로 남기고, 가정의 `evidence`에 그 ID를 적는다.
- **실행:** 가정을 확인하는 일이 크면 Issue(05)로 만든다. Moon에서는 Spike가 이것이다.

---

## 8. 다른 규칙과의 관계 (바뀌는 곳)

| 원본 | 지금 | 바꿀 것 |
|---|---|---|
| `version-moon.md` §11 Assumption List | AI가 5W2H 표를 만들고 칸마다 "요청 / 가정 / 빈칸" 표시 | 이 명세의 "표시"에 해당한다고 가리킨다. 위험이 큰 가정은 기록으로 정리한다 (아직 Moon을 고치지 않음) |
| 프로젝트의 확인 목록 (`verification-todo.md`, `TODO.md`) | 이름과 형식이 프로젝트마다 다르다 | "확인 목록"으로 부르고, 기록으로 정리할 기준(3.2)을 따른다 |
| project-starter | `records/02.assumptions/`와 양식 `templates/assumption.md`를 더했다 (v0.8.0) | — |

---

## 9. 검토 중인 항목

검토 중인 항목은 따르지 않는다. 결정되면 본문으로 옮긴다.

1. **확인하지 않은 가정의 상한.** 결정 후보처럼(04.decision §7.10) `open` 가정이 몇 개 넘으면 멈출지.
2. **`check_by`가 지난 가정.** 날짜가 지나면 Agent가 알리게 할지 (Moon의 Watch처럼).
3. **`impact`와 결정의 `risk_level`의 관계.** 같은 값 목록을 쓰지만, 묶을지.
4. **기존 확인 목록:** STDS001 `verification-todo.md`, KEDP001 `TODO.md`를 언제 기록으로 정리할지.
