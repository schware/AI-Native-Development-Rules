# AI Native Development Rules

AI Agent와 함께 개발할 때 **사람의 요청과 AI의 제안 그리고 사람의 결정 사이에 경계를 세우기 위한** 규칙을 만드는 공간입니다.

## 처음이라면

| 이런 분이라면 | 먼저 볼 문서 | 그다음 |
|---|---|---|
| 새 프로젝트를 시작하려는 분 | [`project-starter/START.md`](project-starter/START.md) | [`docs/methodology/sunmoon.md`](docs/methodology/sunmoon.md) "먼저 한 장으로" |
| 이 방식으로 어떻게 일하는지 알고 싶은 분 | [`docs/methodology/sunmoon.md`](docs/methodology/sunmoon.md) "먼저 한 장으로" | [`version-sun.md`](docs/methodology/version-sun.md), [`version-moon.md`](docs/methodology/version-moon.md) |
| 지금 규칙 원문을 찾는 분 | [`specification/README.md`](specification/README.md) | 필요한 영역 명세 (01~05) |
| 이 규칙에 기여하려는 분 | [`docs/methodology/sunmoon.md`](docs/methodology/sunmoon.md) 부록 A (후보와 시험 방법) | [`docs/DECISION-LOG.md`](docs/DECISION-LOG.md), 정비 기록 [`docs/aind-review-2026-12.md`](docs/aind-review-2026-12.md) |

## 왜 만들었나

AI Agent 과 함께 작업을 진행해야 하는 시대에 최소한의 규칙을 만들어야 하는 것에 대한 학습을 찾기 위한 작업이다. 
AI Agent 과 작업에서의 문제점 

- AI가 내놓은 답이 정답처럼 보여 그대로 넘어간 적이 많다.
- 문제가 드러나면 처음부터 다시 만드는 일이 반복된다.
- 결정의 근거는 AI Agent 채팅 속에만 묻혀서 다시 찾으려면 대화를 전수 조사 해야 한다.
- 대화를 전수 조사 하더라도 결정에 대한 부분은 사소한 단어가 결정의 근거가 된다.

이 저장소는 그 경험에서 출발한다. 결정을 드러내고 기록하는 약속을 하나씩 만들어 가는 과정을 담어 가려고 한다.

## 방향성

이 규칙은 생각을 설계하는 일을 돕습니다. 목표는 시간이 흘러도 살아남는 시스템입니다.

무엇을 만들든 다음 세 가지를 묻습니다.

- 기술적으로 맞는가
- 유지보수가 가능한가
- 10년 뒤에도 괜찮은가

AI Agent과 작업하는 것이 제품을 찍어내는 것이 아닌 이후 작업하기 위한 것을 목표로 해야 한다.

## 현재 버전

`v0.8.0` (초안). 영역을 다섯 개(01~05)로 정리했다. `0.x` 버전은 실험과 초안 단계입니다(00.common §11.4).

## 시작하기

새 프로젝트를 이 규칙으로 시작하려면 [`project-starter/START.md`](project-starter/START.md)를 따릅니다.

## 일하는 방식: SunMoon

규칙(AI ND)과 진행 방식(Sun, Moon), 일을 맡기는 실험(AI NR)을 하나의 흐름으로 본 지도는 [`docs/methodology/sunmoon.md`](docs/methodology/sunmoon.md)에 있습니다. 규칙이 아니라 작업 방식과 규칙 후보를 설명하는 문서입니다.

```text
AI ND     결정과 기록의 바닥 규칙            specification/
 ├ Sun    관문 앞: 되돌리기 어려운 것을 먼저 확정  docs/methodology/version-sun.md
 ├ Moon   관문 뒤: Issue 하나씩 나아간다        docs/methodology/version-moon.md
 └ AI NR  일 하나를 카드 한 장으로 맡긴다 (실험)  aidev-nr-lab
```

## 구성

| 경로 | 내용 |
|---|---|
| [`specification/`](specification/) | 명세. 지금 따르는 기준입니다 |
| [`specification/00.common/`](specification/00.common/) | 모든 영역에 공통인 규칙 |
| [`specification/01.idea-space/`](specification/01.idea-space/) | Learning: 프로젝트 전의 생각 (초안) |
| [`specification/02.assumptions/`](specification/02.assumptions/) | 확인하지 않고 진행하는 것 (초안) |
| [`specification/03.evidence/`](specification/03.evidence/) | 실제로 확인한 결과 (초안) |
| [`specification/04.decision/`](specification/04.decision/) | 결정 기록 규칙 |
| [`specification/05.execution/`](specification/05.execution/) | Issue, Pull Request, Git으로 실행하기 (초안) |
| [`project-starter/`](project-starter/) | 새 프로젝트를 시작할 때 복사하는 파일과 예시 |
| [`docs/`](docs/) | 실제 프로젝트에 적용하며 모은 경험과 다음 버전 후보 |
| [`docs/methodology/`](docs/methodology/) | 진행 방식 Sun, Moon과 이를 잇는 SunMoon (후보) |
| [`docs/DECISION-LOG.md`](docs/DECISION-LOG.md) | Rules의 결정 이력. 새 형식으로 정리할 예정입니다 |

이전 버전, 명세 이전의 프레임워크 문서, 초기 대화 기록은 `v0.5.2`부터 저장소에서 뺐습니다. 필요하면 `v0.5.1` 이하 tag의 `archive/`에서 볼 수 있습니다.

## 상태

작업 중인 초안(Working Draft)입니다. 규칙은 `specification/`에서 관리하고, 실제 프로젝트에 적용해 보면서 다음 버전으로 발전시킵니다.
