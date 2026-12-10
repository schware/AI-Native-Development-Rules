---
title: "AI ND 정비 기록 2026-12"
status: draft
created_at: "2026-12-11"
drafted_by: ai_agent
base: "PR #2 branch docs/aind-v0.8.0-areas (c591d8f + 작업 트리)"
---

# AI ND 정비 기록 2026-12

한 달에 한 번 하기로 한 정비(`docs/aind-entry-and-learning.md` 8.6절)의 첫 기록이다. PR #2(영역을 01~05로 정리, v0.8.0)를 merge하기 전에 전체를 다시 검토했다.

- 결과는 00.common §12.4의 네 단계로 나눈다: **Blocking**(반영 전에 해결), **Warning**(사람이 확인할 위험), **Suggestion**(선택), **No Issue**(확인했고 문제 없음).
- 이 검토는 변경을 만든 session이 직접 했다. 그래서 00.common §12.3의 **독립 AI 검토를 대신하지 못한다** (B-1).

---

## 0. 검토하면서 이미 고친 것

| # | 내용 | 찾은 사람 |
|---|---|---|
| F-1 | 번호를 바꿀 때 폴더 이름(`07.decision` 등)만 바꾸고, 괄호 안 숫자("결정(07)", "근거(04)")를 놓쳤다. 다섯 파일 16곳. `specification/README.md`의 흐름 문장이 "Learning(01) → 가정(03)과 근거(04) → 결정(07) → 실행(08)"으로 남아 있었다 | **Sun&Moon** |

F-1에서 배운 것: 이름을 바꿀 때 **이름이 붙은 곳만 찾으면 숫자만 쓴 곳을 놓친다.** 다음부터는 바꾸기 전에 숫자만 쓴 곳도 함께 찾는다.

---

## 0.1 고친 결과 (같은 날, PR #2에 함께 올림)

| 항목 | 고친 것 |
|---|---|
| B-2 | `version-moon.md` §11 Spike와 §13 문서 표가 `03.evidence`를 따르게 했다 |
| B-3 | `project-starter/START.md` "새 버전으로 옮길 때"에 v0.8.0으로 옮길 때 바꿀 두 줄을 적었다. 예시도 v0.5.3...v0.8.0으로 |
| W-1 | `docs/DECISION-LOG.md`에 DEC-027~DEC-033을 적었다. 확인받지 않은 두 가지(Issue 크기, 인계 문서)는 "미확인 draft"에 넣었다. DEC-018에 현재 상태 메모를 붙였다 |
| W-2 | methodology README §3.1이 `05.execution` §3.1을 가리키게 했다 |
| W-3 | methodology README §3.3·§3.6, `version-moon.md` §4·§8.2가 원본(04.decision, 00.common §4, 05.execution)을 가리키게 했다. Sun과 Moon에만 있는 것만 남겼다 |
| W-4 | `sunmoon.md` 부록 A "후보 한눈에" 표에 상태 칸을 더하고 A-12~A-15를 붙였다. §5.1 Learning의 원본을 `01.idea-space`로 바꿨다 |
| W-5 | project-starter에 `docs/plan.md`, `docs/journey.md` 빈 틀, Issue 양식, 근거·가정 기록 양식을 더했다 |
| W-6 | `01.idea-space` §3.1: Learning 저장소도 `project.yaml`과 `.framework` submodule을 둔다. `learning_id`는 `project_id`다 |
| W-7 | `01.idea-space`: Learning의 결정은 카드에만 적는다. `decisions.md`를 두지 않는다 |
| W-8 | `01.idea-space` §11 7번 검토 항목으로 남겼다 (Sun&Moon이 정할 것) |
| S-1 | README 맨 위에 "처음이라면" 독자별 시작 경로 |
| S-2 | START.md에 bash 복사 명령 (git 명령은 같다) |
| S-3 | PR 템플릿에 근거·가정 기록 항목 |

고친 뒤 명세 사이의 절 번호 참조를 다시 기계로 검사했다. 깨진 참조 없음.

**남은 것 (Sun&Moon이 정할 것):** B-1 독립 AI 검토 방법, W-8 TKIK001의 역할, W-9 명세의 비공개 프로젝트 이름, W-10 상태 이름 표, W-11 "Version" 표현, 미확인 draft 두 가지(Issue 크기, 인계 문서).

---

## 0.2 독립 AI 검토(PR #2)와 반영

독립 검토 보고서: `docs/evidence/2026-12-11-pr2-independent-review.md` (Blocking 1 / Warning 9 / Suggestion 8)

**이 자체 검토가 틀린 곳 (독립 검토가 찾음)**
- 4절 No Issue "옛 영역 이름과 옛 폴더 번호는 남아 있지 않다"는 **틀렸다.** 04.decision §8.2의 "기회, 비전"과 유형 코드 P 예시, 01의 "(→ 프로젝트의 07)"이 남아 있었다. F-1에서 배운 것("숫자만 쓴 곳도 찾는다")을 이름이 붙은 다른 표현에는 적용하지 못했다.
- 4절 No Issue "권한 표가 서로 맞는다"는 01의 `growing`을 놓쳤다.
- B-3은 기존 프로젝트 `CLAUDE.md`의 읽을 경로를 빠뜨려 해결되지 않았다.
- 미확인 draft 두 가지를 "Sun&Moon이 정할 것"으로만 남겼는데, 이미 본문에 들어가 있어서 그대로 merge하면 확인되지 않은 규칙이 공식 규칙이 된다.

**반영한 것**

| 독립 검토 | 반영 |
|---|---|
| W-1 | 04.decision §8.2와 예시를 고쳤다(아이디어 카드, 가정 `A`). 01의 "07"을 `04.decision`으로 |
| W-2 | START.md v0.8.0 안내에 `CLAUDE.md` 읽을 경로를 바꾸라는 줄을 더했다 |
| W-3 | merge 뒤 tag를 만드는 일을 PR 본문의 merge 절차에 적는다 |
| W-4 | 확인한 결과(독립 검토 보고서 포함)는 `03.evidence`, 원본을 모아 보여 주는 파생 결과는 `reports/`로 나눴다 (00.common §6.8, §10.1) |
| W-5 | 01에 상태 전환 표를 넣고, `growing`도 사람만 바꾸게 했다 |
| W-6 | 정하지 않고 01 §11 8번 검토 항목으로 분명히 남겼다 (Sun&Moon이 정할 것) |
| W-7 | 작은 선택은 근거 문서가 아니라 Pull Request 본문의 "정한 것" 칸에 적게 했다 |
| W-9 | `docs/aind-entry-and-learning.md`의 로컬 경로를 뺐다. 비공개 프로젝트 이름은 Sun&Moon이 정한다 |
| S-1~S-8 | 모두 반영. S-2는 `idea_space` 키를 starter에서 뺐다. S-3은 양식의 `drafted_by`를 빈칸(`<human|ai_agent|mixed>`)으로. S-4는 `checked_by`, `checked_at`을 더했다 |

**B-1·W-8 처리 (Sun&Moon, 2026-12-11):** 인계 문서 규칙은 확인했다(DEC-034). project-starter에 `docs/handoff.md` 빈 틀도 넣었다. Issue 크기 규칙은 "작업하다 보면 크기가 보인다"며 다음 달 정비로 미뤘다. 본문에서 빼고 `05.execution` §11 1번 검토 항목으로 옮겼다.

**남은 것 (Sun&Moon이 정할 것, merge를 막지 않음):** W-6 Learning 규칙 범위, W-9 비공개 프로젝트 이름, 그리고 자체 검토의 W-8(TKIK001 역할), W-10, W-11.

---

## 0.3 두 번째 독립 AI 검토와 반영

보고서: `docs/evidence/2026-12-11-pr2-independent-review-2.md` (Blocking 2 / Warning 5 / Suggestion 1, 대상 `b2f9243`)

- DEC-027~033에 Sun&Moon의 확인 표시를 남겼다.
- 새 저장소의 첫 commit만 Pull Request 예외로 정했다 (Sun&Moon 확인).
- 03.evidence `superseded`도 사람만 바꾼다. methodology README §5가 01.idea-space를 가리킨다.
- 첫 번째 검토에서 고친 것(`growing`, 01의 "07", 로컬 경로)은 두 번째 검토가 본 commit 뒤에 들어갔다.
- **merge 순서:** PR #2 merge → `main`에 tag `v0.8.0` → 다음 새 프로젝트에서 v0.8.0으로 시작해 본다 (Sun&Moon, 2026-12-11).

---

## 1. Blocking: merge 전에 해결

### B-1. PR #2는 독립 AI 검토 대상인데 하지 않았다

- **근거:** 00.common §12.3은 다음 변경에 독립 AI 검토를 요구한다: Common의 의미 변경, 영역 명세의 핵심 개념 변경, ID 구조 변경, 여러 기록에 영향을 주는 일괄 변경. PR #2는 넷 모두에 해당한다 (영역 세 개 제거, 번호 변경, 유형 코드 P·O·V 제거, 영역 명세 네 개 추가).
- **지금까지 받은 외부 AI 검토(R1~R8)는 `sunmoon.md`가 대상**이었고 PR #2가 아니다.
- **해결 방법 (Sun&Moon이 고름)**
  - 새 session에 PR #2를 독립 검토하게 한다. 검토 session은 고치지 않고 Blocking/Warning/Suggestion/No Issue로만 보고한다. 보고서는 03.evidence의 방식을 따른다.
  - 또는 독립 검토를 할 수 없는 이유를 적고 사람의 별도 검토로 대신한다 (§12.4 마지막 문단).

### B-2. Spike 결과물의 자리가 두 규칙에서 서로 다르다

- `version-moon.md` §11, §13: Spike 결과물은 `docs/evidence/<결정 ID>/` 폴더
- `03.evidence` §3.1: 수집 문서는 `docs/evidence/YYYY-MM-DD-<이름>.md`
- 지금 둘 다 살아 있어서 Agent가 어느 쪽을 따를지 정할 수 없다 (00.common §5.3 충돌).
- **고칠 것:** Moon의 두 곳을 "03.evidence를 따른다"로 바꾼다. 03.evidence §8이 이미 이렇게 하겠다고 적어 두었다.

### B-3. v0.8.0으로 옮기는 프로젝트를 위한 안내가 없다

- 기존 프로젝트는 `project.yaml`에 `specification/07.decision/README.md`와 `records/07.decision`을 적어 두었다. v0.8.0으로 옮기면 명세 경로가 깨진다.
- `project-starter/START.md` "새 버전으로 옮길 때"의 예시는 아직 `v0.6.0`이다.
- **고칠 것:** START.md에 v0.8.0으로 옮길 때 바꿀 두 줄을 적는다: `area_specs.decision.path`는 `04.decision`으로, `records.decision`은 기존 폴더 그대로 두어도 된다.

---

## 2. Warning: 사람이 확인할 것

### W-1. Rules 저장소가 자기 결정을 저장소에 남기지 않았다

- `docs/DECISION-LOG.md`의 원칙: "저장소에 기록된 것만 결정으로 인정한다 (DEC-013)". 마지막 기록은 DEC-026이다.
- 오늘 내린 큰 결정들이 어디에도 결정으로 남아 있지 않다.
  - 영역을 다섯 개로 정리하고 01~05로 번호를 다시 매긴다, v0.8.0
  - 근거·가정·아이디어는 수집할 때 ID가 없고, 정리할 때 ID가 생긴다
  - 모든 변경은 Pull Request로 올린다 (혼자 하는 프로젝트도)
  - AI ND와 Learning은 저장소 두 개를 나란히 두고 session 두 개로 관리한다 (A안)
  - 한 달에 한 번 정비한다
  - sunmoon.md에는 사례를 최소한만 넣는다
- 지금은 명세 머리말과 대화에만 있다. **규칙을 만드는 저장소가 자기 규칙(결정은 기록으로)을 지키지 않는 상태**다.
- **고칠 것:** DECISION-LOG에 DEC-027부터 이어서 적는다. 형식은 기존 표를 따른다.

### W-2. 작업을 맡기는 형식이 두 가지다

- methodology README §3.1 "작업 요청 형식": 무엇을 / 요구 목록 / 지킬 것 / 하지 말 것 / 관련 결정 / 끝나면
- 05.execution §3.1 Issue: 할 일 / 끝났다는 기준 / 하지 말 것 (+ 먼저 정할 것, 관련 기록, 위험 등급)
- "끝났다는 기준"이 §3.1에는 없다. 실제 프로젝트(TKIK001, LUSB001)는 05 쪽으로 쓰고 있다.
- **고칠 것:** 05를 원본으로 하고, methodology §3.1은 05를 가리킨다.

### W-3. 같은 내용이 두 곳에 있다

| 내용 | 원본으로 둘 곳 | 가리키게 할 곳 |
|---|---|---|
| 결정 기록을 쓸 때 지킬 것 | 04.decision | methodology README §3.3 |
| 공통 문서 목록 (plan, journey, 결정 기록, current-state) | 00.common §4, 05.execution §7 | methodology README §3.6 |
| Issue, branch, PR | 05.execution §3·§5 | version-moon.md §4·§8.2 |

methodology README §2.3은 "요약은 만들지 않고, 원본은 한 곳에 두고 가리킨다"고 했다. 영역 명세가 생기면서 이 원칙에 어긋나는 곳이 생겼다.

### W-4. `sunmoon.md` 부록 A가 명세보다 뒤처졌다

| 후보 | 지금 |
|---|---|
| A-3 들여오기 | 01.idea-space §8이 이 후보를 따르라고 가리킨다. 아직 후보 |
| A-5 선행 결정 칸 | 05.execution §3.1 "먼저 정할 것"이 비슷한 일을 한다 |
| A-6 완료 증거 종류 | 03.evidence `evidence_type`이 일부를 맡는다 |
| A-7 code-standards | 05.execution §7이 가리킨다 |
| A-10 첫 화면 지도 | README에 들어갔다 (f8578d7) |
| A-12~A-15 | `docs/aind-entry-and-learning.md`에서 제안했지만 부록 A에 붙이지 않았다 |
| §5.1 Learning "원본 없음" | 01.idea-space가 생겼다 |

- `sunmoon.md`는 "검토로는 고치지 않는다"고 정했다. 그래도 **가리키는 곳이 바뀐 것**은 사실이므로 고쳐야 한다. 후보마다 "명세에 들어감 / 아직 후보"를 표시하는 정도로 한다.

### W-5. 모두 쓰는데 project-starter에 없는 것

| 없는 것 | 실제 사용 |
|---|---|
| `docs/plan.md`, `docs/journey.md` 빈 틀 | 거의 모든 프로젝트. 지금까지 새 프로젝트마다 손으로 만들었다 |
| Issue 양식 (세 칸) | 05.execution §10이 더하겠다고 적었다 |
| 근거, 가정 기록 양식 | 03, 02 명세에 YAML 예시만 있다 |

### W-6. Learning 저장소의 ID와 설정이 정해지지 않았다

- 01.idea-space §5.1은 아이디어 카드 ID를 `<learning_id>-I001`로 했지만, Learning 저장소에는 `project.yaml`이 없다. ID 중복을 무엇으로 확인하는지 없다.
- **제안:** Learning 저장소도 AI ND 프로젝트처럼 `project.yaml`과 `.framework` submodule을 둔다. `project_id`는 Learning용 ID(예: `LEARN001`).
  - 그러면 Learning session이 `.framework` 안의 Rules를 **같은 공간에서 읽기만** 할 수 있다. Sun&Moon이 처음 말한 "같은 공간을 보면서 session 두 개로 관리"가 submodule로 이루어진다.
  - Rules를 고치는 것은 여전히 AI ND session이 Rules 저장소에서 한다.

### W-7. Learning 안에서도 결정이 두 곳에 적힌다

- 01.idea-space는 `decisions.md`("Learning에서 정한 것")와 아이디어 카드의 "사람이 정한 것 / Agent 제안만"을 둘 다 둔다. Learning 안에서 같은 결정이 두 곳에 적힐 수 있다.
- **제안:** Learning의 결정은 카드에만 둔다. `decisions.md`는 두지 않거나, 카드 목록(파생 결과)으로만 쓴다.

### W-8. 생각을 모으는 곳이 두 군데로 읽힌다

- 01.idea-space와 정리 문서는 TKIK001을 "모으는 곳 후보"로 적었다. 그런데 01은 Learning 저장소(GitHub, private)에 모은다고 한다.
- TKIK001은 서버 폴더의 Markdown과 서버 안의 Git으로 보관하는 앱이고, GitHub 저장소가 아니다.
- **Sun&Moon이 정할 것:** TKIK001은 Learning의 원본인가, 아니면 Learning 원본을 읽고 공개하는 도구인가.

### W-9. 공개 명세에 비공개 프로젝트 이름이 들어 있다

- `sunmoon.md`는 "프로젝트 이름은 각 프로젝트 기록에 둔다"고 정해서 이름을 뺐다.
- 그런데 새 명세의 "근거" 줄에는 비공개 저장소 이름(LUSB001, STDS001, KEDP001의 `docs/TODO.md`, learn-DEVP001, aidev-soue002)이 들어 있다. public 저장소에 올라간다.
- **Sun&Moon이 정할 것:** 명세의 근거 줄에도 같은 원칙을 적용할지 (이름 대신 "프로젝트 세 곳"처럼).

### W-10. 같은 상태 이름이 영역마다 다른 뜻이다

- `open`: 01에서는 "카드를 정리했고 아직 정하지 않음", 02에서는 "확인하지 않음"
- 00.common은 상태를 영역마다 정하게 해서 규칙 위반은 아니다. 하지만 사람과 Agent가 헷갈릴 수 있다.
- **제안:** 00.common에 영역별 상태를 한눈에 보는 표 하나만 두고, 뜻은 각 영역 명세에서 정의한다.

### W-11. "Version Sun / Version Moon" 표현이 남아 있다

- methodology 문서 세 곳에 10번 남아 있다. "Version"을 뗄지는 Sun&Moon이 정하기로 남겨 두었다.

---

## 3. Suggestion: 선택

| # | 내용 |
|---|---|
| S-1 | README 맨 위에 "처음이라면" 독자별 시작 경로 (정리 문서 2절, G-1) |
| S-2 | START.md의 PowerShell 명령 옆에 bash 명령 (G-5) |
| S-3 | PR 템플릿에 근거·가정 기록 항목 (`sources`가 있다, 위험 수용은 사람이 했다) |
| S-4 | 01, 02, 03이 같은 모양("정리할 때 ID, 사람이 받아들임")을 쓴다. 실제로 써 본 뒤 00.common으로 올릴 후보 (00.common §2.3, §13) |
| S-5 | 00.common §10.5의 지표(`rework_count`, `inconsistency_count`, `review_lead_time`, `governance_overhead`)를 월간 정비에서 세 본다 |
| S-6 | 월간 정비 기록의 자리와 이름을 정한다 (예: `docs/reviews/aind-YYYY-MM.md`) |

---

## 4. No Issue: 확인했고 문제 없음

| 확인한 것 | 결과 |
|---|---|
| 명세 사이의 절 번호 참조 (00.common, 01~05, methodology, Moon, Sun) | 모두 실제 절을 가리킨다. 기계로 검사했다 |
| 옛 영역 이름(`problem-space` 등)과 옛 폴더 번호 | 00.common의 변경 안내 문장 외에는 남아 있지 않다 |
| 00.common §5.2(AI가 혼자 할 수 없는 일)와 01~05의 권한 표 | 서로 맞는다. 사람만 하는 상태 변경, 위험 수용, Git 작업이 일관된다 |
| 00.common §6.7 `confirmed_by`와 03.evidence `confirmed` | 뜻이 같다 ("공식 기록에 포함할 수 있다고 사람이 판단") |
| 00.common §8.6 "공통 `withdrawn` 상태는 두지 않는다"와 03.evidence `withdrawn` | 영역별 생명주기로 정의했으므로 맞는다 |
| 00.common §7.2 유형 코드 | I, A, E, D. 05.execution은 파일 기록이 없어 코드가 없다. 맞는다 |
| 기존 프로젝트 | 모두 v0.5.3에 고정되어 있어 PR #2가 바로 영향을 주지 않는다 |

---

## 5. 고치는 순서 (제안)

| 묶음 | 항목 | 성격 |
|---|---|---|
| 1 | B-2, B-3, W-2, W-3 | 겹친 것을 한 곳으로 모은다. 가리키기만 바꾼다 |
| 2 | W-1 (DECISION-LOG에 오늘 결정 적기), W-4 (sunmoon 부록 A 상태 표시) | 기록 정리 |
| 3 | W-5 (project-starter 빈 틀과 양식) | 새 프로젝트를 위한 준비 |
| 4 | W-6, W-7 (Learning 설정과 결정 자리) | Learning 명세 보완 |
| 5 | S-1, S-2, S-3 | 들어가는 문 |
| Sun&Moon이 정할 것 | B-1 (독립 검토 방법), W-8 (TKIK001의 역할), W-9 (명세의 프로젝트 이름), W-10, W-11 | 한 번에 하나씩 묻는다 |
