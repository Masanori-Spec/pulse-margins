# PulseMargins 1.0 | 2回の集計から、同じ人の回答変化の限界を求める

[配布ZIPをダウンロード](./PulseMargins-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


「難しい・ふつう・易しい」の回答数が、1回目の **2・2・1人** から、2回目は **1・2・2人** に変わった。何人が前より「易しい」と答えたのだろう？

同じ5人が回答したなら **少なくとも1人、最多で4人** が上の段階に移った。一方、両方の回に回答したのが3人だけなら、分布は同じでも **0人から3人**。上の段階の回答が増えたことだけでは、再回答者の意見が変わったとは言い切れない。

PulseMargins は2回分の集計と、この設問に両方で回答した人数から、再回答者の「上昇・同じ・下降」の最小・最大を計算する。各端点を実現する内訳表も確認できる。氏名や個人別データは不要。添付の例はすべて架空。

## 使い方

1. ZIP を展開し、同じフォルダーの `index.html` をブラウザーで開く。インストール・サーバー・ネット接続は不要。
2. 段階を低い順に、1行ずつ「段階名 | 1回目の人数 | 2回目の人数」と入力する。両回で同じ意味・順序の尺度を用い、欠測を除外する。
3. 両回で**この設問**に答えた人数を入力し、「範囲を計算」を押す。2回目の回答総数や調査への登録人数とは区別する。人数不明の場合、入力値は仮定にすぎない。
4. 「見る端点」を切り替えて内訳を確認する。中央は両回回答者の人数、右端の合計列の隣は1回目のみ、下端の合計行の上は2回目のみ。「全6例をJSON保存」で入力値と6通りの端点の例を出力する。

**読み方：** 最小値・最大値はそれぞれ可能な例があるという意味で、観測値・予測・信頼区間ではない。上限同士は足せない。範囲の途中の整数すべてが可能とも限らない。例えば2段階に各1人ずつ、両回とも同じ2人なら、変化なしは0人か2人で、1人にはならない。

## English quick start

Use PulseMargins when you have two unweighted histograms for the same ordered question and know exactly how many people answered that question in both waves. For each direction (up, unchanged, down), get the tight lower and upper counts among repeat respondents. Select an endpoint to see one possible transition table that meets both histograms and the overlap. A respondent who only answered once is not classified as rising, staying or falling.

Extract the ZIP and open `index.html`. Select **English**, load **Full overlap**, then **Partial overlap**. The distributions stay fixed; the guaranteed number who moved up falls from one to zero. The table is a mathematical example, never an inferred individual record. Each bound is separate: do not combine maxima, assume intermediate counts are all possible, or infer population effects or causes.

### CLI and input

The static UI needs no runtime installation. For the CLI and core checks, use Node.js (tested with v24). No npm packages are required.

```sh
node cli.js examples/full.json
node cli.js examples/partial.json --json
node cli.js - --json < examples/turnover.json
node tests/verify.js
node tests/ui.js
```

Example: `{"labels":["Low","Medium","High"],"before":[2,2,1],"after":[1,2,2],"overlap":5}`. Returns **rise 1–4, same 0–4, fall 0–2**. JSON includes the six example tables, category-specific counts seen only in one wave, and all direction totals for each table.

- Use 2–12 categories in identical ascending order. Each count is an integer from 0 to 1,000,000; overlap may be zero and cannot exceed the smaller wave total. Each person contributes at most one answer per wave. No weights, rounded percentages, inferred item nonresponse or individual records.
- Category labels are optional in JSON. When present they must be unique, nonempty, at most 40 UTF-16 units, without surrounding whitespace or ASCII control characters. The browser editor uses a vertical bar as its delimiter; choose labels without that character there.
- The CLI accepts UTF-8 input up to 64 KiB. Output is a summary by default; `--json` includes tables indexed as initial-category row, final-category column. Invalid input exits with status 2.

### Why the endpoints are exact

For a selected direction, create a flow network from the first-wave category capacities to second-wave category capacities using just the cells with that direction. The maximum flow, capped at the requested overlap, gives the largest possible count of this type. If the cap is not reached, no preferred cell can have residual capacity on both its row and its column (it would permit another unit of flow). The remaining pairs can therefore be filled using other cells until the requested overlap is met. For a minimum, maximize all cells outside the selected direction and subtract from overlap. Every constructed table has integer entries and leaves explicit unmatched margins. This is an application of standard flow methods.

### Comparisons and scope

The [Qualtrics EX Comparison Widget](https://www.qualtrics.com/support/employee-experience/creating-ee-project/dashboards-tab/widgets-ee/analysis-widgets-ee/comparison-widget-ee/?parent=p002467) breaks out question results by groups and can display distributions, counts and means. PulseMargins answers a different, narrower question: what changes are forced or possible from two marginals plus a known overlap? This compares the documented widget, not every feature of the platform.

[Pew Research Center’s American Trends Panel methodology](https://www.pewresearch.org/methods/2015/04/08/building-pew-research-centers-american-trends-panel/) explains why repeated interviews with the same people can measure individual change. When linked answers exist, use their actual cross-tabulation. When only unlinked totals remain, this tool bounds what is possible; it cannot recover the observed transitions. Neither source validates this implementation. Adoption and demand have not been tested.

See verification notes（配布ZIP内: `VERIFICATION.md`） for executed tests and limitations. MIT license, see [LICENSE](LICENSE).
