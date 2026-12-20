**日本語** · [한국어](https://github.com/ritsu-works/ritsu-works/blob/main/README.ko.md) · [English](https://github.com/ritsu-works/ritsu-works/blob/main/README.en.md)

Ritsu（リツ）です。ソフトウェア工学と数学を専攻しています。気になった問いを、手元で確かめられるコードや証明にして公開しています。

### [LaneLab](https://github.com/ritsu-works/autonomous-driving-decision-simulator)　車線を変えるか、そのまま進むか

[![高速道路で左車線に移る自車と、水色で示した予測経路](https://raw.githubusercontent.com/ritsu-works/autonomous-driving-decision-simulator/main/docs/highway.webp)](https://ritsu-works.github.io/autonomous-driving-decision-simulator/)

時速 90 km、前の車まで約 49.8 m。高速道路のシナリオでシードを `42` にすると、最初の判断から差が出ます。期待報酬を最大化する方策は**左へ車線変更**し、ルールベースの方策は**直進**します。

[ブラウザーで試す](https://ritsu-works.github.io/autonomous-driving-decision-simulator/) · [判断の根拠を読む](https://github.com/ritsu-works/autonomous-driving-decision-simulator/blob/main/docs/model.md) · TypeScript / Canvas

### [A357604](https://github.com/ritsu-works/a357604-lean/blob/main/README.ja.md)　数列の増加幅はいつ記録を更新するか

記録を更新する位置は **1、15、63、255、511、…** と続きます。たとえば `n = 15` では数列の値が 6 から 8 に増え、増加幅が初めて 2 になります。記録の位置が素数でない正のメルセンヌ数 `2^j − 1` と一致することを、[すべての正の整数について Lean 4 で証明しました](https://github.com/ritsu-works/a357604-lean/blob/main/A357604.lean#L644)。

### [A338422](https://github.com/ritsu-works/a338422-lean)　図形の頂点はいくつあるか

円周を 4 等分する点から、それぞれ `n` 方向に線を伸ばします。OEIS A338422 の規則で数えると、[`n = 9` のときの頂点は **152 個**](https://github.com/ritsu-works/a338422-lean/blob/main/Example.lean)です。頂点数の公式を、**3 ≤ n ≤ 642 の全 640 通り**について [Lean 4 で証明しました](https://github.com/ritsu-works/a338422-lean/blob/main/A338422.lean)。

### [IEIP_Study](https://github.com/ritsu-works/IEIP_Study)　「4」と答えたのに、なぜ「10」？

韓国の情報処理技師の実技試験で間違えた 6 問を、C・Python・SQL で振り返りました。[12 番の浅いコピー](https://github.com/ritsu-works/IEIP_Study/blob/main/review/2026-04-18_Python_Shallow_Copy.md)では、`+=` で共有しているリストを伸ばすと、元のリストの各行の長さは 1、2、3、4 となり、合計は **10** です。`+` で新しいリストを作って代入すると **4** のままです。[両方を試せるコード](https://github.com/ritsu-works/IEIP_Study/blob/main/examples/12_shallow_copy.py)
