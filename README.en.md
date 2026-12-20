[日本語](https://github.com/ritsu-works) · [한국어](https://github.com/ritsu-works/ritsu-works/blob/main/README.ko.md) · **English**

Hi, I’m Ritsu. I’m double majoring in software engineering and mathematics. I share the questions I’m working on, along with code and proofs you can check yourself.

### [LaneLab](https://github.com/ritsu-works/autonomous-driving-decision-simulator/blob/main/README.en.md)　Change lanes or keep going?

[![A car following the turquoise path into the left lane on a three-lane highway](https://raw.githubusercontent.com/ritsu-works/autonomous-driving-decision-simulator/main/docs/highway.webp)](https://ritsu-works.github.io/autonomous-driving-decision-simulator/)

The car is traveling at 90 km/h with about 49.8 m to the vehicle ahead. In *Highway cruise* with seed `42`, the two policies disagree on the very first move. The expected-reward policy **moves left**. The rule-based policy **keeps going straight**.

[Run the simulator](https://ritsu-works.github.io/autonomous-driving-decision-simulator/) · [See how the scores are calculated](https://github.com/ritsu-works/autonomous-driving-decision-simulator/blob/main/docs/model.md) · TypeScript / Canvas

### [A357604](https://github.com/ritsu-works/a357604-lean)　When does a jump beat all earlier jumps?

The first increase is 1. The next record comes at `n = 15`, when the sequence rises from 6 to 8. The first five record positions are **1, 15, 63, 255 and 511**. I [proved in Lean 4](https://github.com/ritsu-works/a357604-lean/blob/main/A357604.lean#L644) that for **every positive index**, a strict record occurs exactly when the index is a nonprime Mersenne number `2^j − 1`.

### [A338422](https://github.com/ritsu-works/a338422-lean)　How many vertices are there?

Draw rays in `n` directions from each of four equally spaced points on a circle. Under the counting rules of OEIS A338422, [`n = 9` gives **152 vertices**](https://github.com/ritsu-works/a338422-lean/blob/main/Example.lean). I [proved the vertex formula in Lean 4](https://github.com/ritsu-works/a338422-lean/blob/main/A338422.lean) for **all 640 integers from 3 through 642**.

### [IEIP_Study](https://github.com/ritsu-works/IEIP_Study)　I wrote 4. Why did Python print 10?

I used C, Python and SQL to revisit six questions I missed on the practical exam for Korea’s information processing certification (정보처리기사). In [the shallow copy example](https://github.com/ritsu-works/IEIP_Study/blob/main/examples/12_shallow_copy.py), `+=` extends the shared inner lists, so the row lengths in the original become 1, 2, 3 and 4, adding up to **10**. Reassigning with `+` creates new lists instead, leaving the original total at **4**.
