[日本語](https://github.com/ritsu-works) · **한국어** · [English](https://github.com/ritsu-works/ritsu-works/blob/main/README.en.md)

안녕하세요, 리츠(Ritsu)입니다. 소프트웨어와 수학을 복수전공하고 있습니다. 공부하다 생긴 질문을 직접 확인해 볼 수 있도록 코드와 증명을 공개합니다.

### [LaneLab](https://github.com/ritsu-works/autonomous-driving-decision-simulator)　차로를 바꿀까, 그대로 갈까?

[![청록색 예상 경로를 따라 왼쪽 차로로 이동하는 차량](https://raw.githubusercontent.com/ritsu-works/autonomous-driving-decision-simulator/main/docs/highway.webp)](https://ritsu-works.github.io/autonomous-driving-decision-simulator/)

시속 90km, 앞차와의 간격은 약 49.8m입니다. ‘고속도로 주행’에서 시드를 `42`로 설정하면 첫 판단부터 달라집니다. 기대보상을 최대화하는 정책은 **왼쪽 차로로 이동**하고, 규칙 기반 정책은 **직진**합니다.

[브라우저에서 실행](https://ritsu-works.github.io/autonomous-driving-decision-simulator/) · [판단 근거 살펴보기](https://github.com/ritsu-works/autonomous-driving-decision-simulator/blob/main/docs/model.md) · TypeScript / Canvas

### [A357604](https://github.com/ritsu-works/a357604-lean/blob/main/README.ko.md)　수열의 증가폭은 언제 새 기록을 세울까?

증가폭이 새 기록을 세우는 위치는 **1, 15, 63, 255, 511, …** 입니다. 예를 들어 `n = 15`에서는 수열의 값이 6에서 8로 오르며 증가폭이 처음으로 2가 됩니다. 기록을 세우는 위치가 소수가 아닌 양의 메르센 수 `2^j − 1`과 정확히 일치한다는 사실을 [모든 양의 정수에 대해 Lean 4로 증명했습니다](https://github.com/ritsu-works/a357604-lean/blob/main/A357604.lean#L644).

### [A338422](https://github.com/ritsu-works/a338422-lean)　꼭짓점은 몇 개일까?

원주를 4등분하는 네 점에서 각각 `n`개 방향으로 선을 뻗습니다. OEIS A338422의 규칙에 따라 세면 [`n = 9`일 때 꼭짓점은 **152개**](https://github.com/ritsu-works/a338422-lean/blob/main/Example.lean)입니다. **3부터 642까지 정수 640개**에 대해 [Lean 4로 꼭짓점 개수 공식을 증명했습니다](https://github.com/ritsu-works/a338422-lean/blob/main/A338422.lean).

### [IEIP_Study](https://github.com/ritsu-works/IEIP_Study/blob/main/README.ko.md)　4라고 답했는데 왜 10이 나올까?

정보처리기사 실기에서 틀린 여섯 문제를 C·Python·SQL로 다시 풀었습니다. [12번 얕은 복사](https://github.com/ritsu-works/IEIP_Study/blob/main/review/2026-04-18_Python_Shallow_Copy.md#한국어)에서 공유하는 안쪽 리스트를 `+=`로 늘리면 원본의 각 행 길이는 1, 2, 3, 4가 되고 합은 **10**입니다. `+`로 새 리스트를 만들어 대입하면 **4**로 유지됩니다. [두 경우를 비교하는 코드](https://github.com/ritsu-works/IEIP_Study/blob/main/examples/12_shallow_copy.py)
