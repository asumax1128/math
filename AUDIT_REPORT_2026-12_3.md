# 南稜ポータル 全体監査 #3（読み取り専用）

- 監査日：2026-12-17
- 対象：`asumax1128/math` の main、コミット `9757f59525555f93075e573e177fed1c5a8b4b93`
- 対象ファイル：HTML **461ファイル**（監査#2 は c64ccbb で217ファイル）
- main のファイルは一切変更していない。このレポートだけを `claude/audit-3` にコミットした
- 修正案はレポート内に書くだけにとどめ、実装はしていない

## 確認方法と表記

- **【機械】**：スクリプトで全件を確認したもの
  - 静的解析：BeautifulSoup（html.parser）で、リンク、id、MathML の子要素数、ビーコン、SVG の座標を確認した
  - 実行時の確認：Playwright（Chromium）を 390×844 で使い、ローカル HTTP サーバーから配信した
    - 127.0.0.1 以外への通信はすべて遮断した。ビーコンも送信していない（要求が出たことだけを数えた）
    - JS エラーは pageerror と console.error を集計した。「Failed to load resource」（外部遮断によるもの）は除いた
- **【検算】**：問題を目視で抽出し、手計算と sympy で解き直したもの
- 深刻度
  - 「答えの誤り」「リンク切れ」は中以上とした
  - 表示崩れは、はみ出し量と、問題文か解説かによって 中／軽微 とした
- 本文中の式は、MathML をテキスト化して引用している。そのため上付きが平たく表示される（例：`x2` は x²）

---

## 0. 要約

| # | 項目 | 結果 |
|---|---|---|
| 1 | リンク整合 | **リンク切れ 1件**（trial-ia-16 の「次へ」→ 存在しない trial-ia-17.html）。それ以外は問題なし |
| 2 | MathML | 問題なし（子要素数の不正 0、`</math>。` 0、math の入れ子 0、根号欠落の疑い 0） |
| 3 | ビーコン | 問題なし（全461ページにあり、最後のスクリプトになっている。実行時も全ページで要求が1回出た） |
| 4 | 重複 id／JS エラー | 問題なし（重複 id 0、実行時エラー 0） |
| 5 | 幅（390px、全ステップ強制表示、ページ全体の scrollWidth） | **超過 48ページ**。100px 超は4ページ（trial-ia-3／trial-ia-2／b2025-3／iibc2024-8） |
| 6 | 答えのスポットチェック | 10シリーズ×3ページ＝30ページを解き直した。**不一致 0** |
| 7 | 図の整合 | 曲線・直線上の印付き点のずれ 0 |
| — | 監査#2 指摘の再発 | 再発 0。監査#2 で40px超だった13ページは、すべて幅内に収まった |

---

## 1. リンク整合

### 指摘

| 深刻度 | ファイル・箇所 | 内容 | 確認 |
|---|---|---|---|
| **中（リンク切れ）** | trial-ia-16.html 449行 | 「次へ：1 関数とグラフ →」の href が `trial-ia-17.html`。このファイルは main に存在しないので 404 になる。trial-ia.html の目次カードは trial-ia-16 までで、trial-ia-17 はほかのリモートブランチにもない | 【機械】 |

- 修正案（実装していない）
  - 次章ができるまでは、リンク先を trial-ia.html（目次）に戻す
  - または、ボタンを無効表示にして「次章は準備中」とする

### 問題なし【機械】

- **内部リンク切れ**：上の1件のみ。全 `href`／`src` のファイル存在と、`#アンカー` 先の id 存在を確認した
- **目次からのリンク先**：0件の欠落
  - 確認した目次：kyokasho、各科目ハブ（math1／matha／math2／mathb／mathiii／mathc）、全章目次
  - すべてのカードのリンク先が main に実在する
- **到達可能性**：index.html から到達できないのは shiken-hani.html だけ（既知・意図的）
- **どの目次にも載っていないページ**：index.html と shiken-hani.html だけ
- **「次へ」チェーン**：35の目次それぞれについて、先頭から「次へ」をたどった
  - 全メンバーを、目次カードと同じ順で途切れずに通過する
  - 例外は trial-ia の終端（上の1件）だけ
  - 対象：calc 26、case 13、cplane 8、cplx 14、curve 11、data 8、diff 19、diffapp 20、expo 13、fig 14、func 14、hyogen 7、integ 29、keiryo 10、life 12、lim 24、mondaishu 1、moshi-b-2024 8、moshi-b-2025 8、moshi-b 8、moshi-ia-2024 4、moshi-iibc-2024 8、niji 11、proof 10、seisu 10、seq 14、shiki 11、shugo 6、space 8、stats 13、trial-ia 16、trig 10、vectors 12、zukei 18（数字は通過ページ数）

## 2. MathML

すべて【機械】で、全461ファイルを確認した。

- **子要素数の不正：0件**
  - 対象：mfrac・msup・msub・msubsup・mover・munderover・mmultiscripts・mroot
- **`</math>。`：0件**
- **math の入れ子：0件**
- **根号欠落の疑い：0件**
  - 「整数 ≒ 小数」の形で、小数が平方根・立方根の値と一致する箇所を全ファイルで抽出した（b2024-3 型の欠落を拾うため）
  - 該当は4件。すべて √ 付きで正しく書かれていた（b2024-3、b2024-4、b3、lim-5）
  - 検算した30ページの中にも根号の欠落はなかった【検算】

## 3. ビーコン

すべて【機械】で確認した。問題なし。

- 全461ページ（目次・ハブを含む）に script.google.com のビーコンがある
  - 欠け 0、重複 0、最後のスクリプトでないもの 0
- 実行時も全461ページで、ビーコンの要求がちょうど1回発生した。送信は遮断済み

## 4. 重複 id・JS 実行時エラー

すべて【機械】で確認した。問題なし。

- 重複 id：0件
- JS 実行時エラー：0件（pageerror と console.error。外部遮断による resource エラーは除外）
  - 確認方法：各ページを読み込み、表示中のボタンを3巡クリックした。「やり直す」「リセット」は除いた
  - `#btnNext` は無効になるまで押した
  - クリック対象のボタンがないのは目次・ハブなど46ページで、これらは読み込み時のエラーだけを確認した

## 5. 幅（390px・全ステップ強制表示・ページ全体の scrollWidth）

### 測定条件【機械】

- 390×844 で読み込んだ
- 次の要素に `display:revert!important` を注入した：`.step, .tabpanel, .problem, .pgroup, .panel, .qpanel, [hidden], [data-stage], .stage-step, .prob-sec, .tab-panel, .prob .qside .qpart, .viz-hidden, .summary li.gate, .fig [data-show-at], section.panel.hidden, details`
- さらに `hidden` 属性を外した
- この状態で `document.documentElement.scrollWidth` と clientWidth（390）を比べた
- 原因要素の特定：overflow で切り取られていない要素のうち、右端が 390 を超える最も外側の要素を取り出した
  - この右端座標は、超過ページで原因を特定するためだけに使った。超過したかどうかの判定は scrollWidth だけで行った

### 結果：超過 48ページ

| 超過量 | ページ数 |
|---|---|
| 100px超 | 4 |
| 40〜100px | 16 |
| 40px以下 | 28 |

| ファイル | 超過(px) | 原因要素数 | 原因 | 最も右へ出る要素（式・表・図） | 位置（id／見出し） |
|---|---|---|---|---|---|
| trial-ia-3.html | 334 | 25 | math | `与式=(5x)3+(2y)3=(5x+2y)((5x)2−5x·2y+(2y)2)=(5x+2y` | — ／ ヒント 1 ― 「3乗 ± 3乗」の形に直す |
| trial-ia-2.html | 322 | 23 | math | `(2a−b)(3a−2b)=2·3a2+{2·(−2b)+(−b)·3}a+(−b)·(−2b)` | — ／ ヒント 1 ― x の係数は「外＋内」 |
| b2025-3.html | 231 | 12 | math（block） | `(x−1)(x−3)+k(x+1)=(x2−4x+3)+(kx+k)=x2+(k−4)x+k+3` ほか `P(x)+kQ(x)=…` | panel-1（ヒント2、543・546行付近） |
| iibc2024-8.html | 178 | 2 | math | `P(x)=(x+ア){イx2−(a+ウ)x+エ(a−オ)} ほか Q(x)=…` | p1（問題文 463行・482行付近） |
| trial-ia-1.html | 87 | 3 | math | `2(A−B)−3(2C−A)=2A−2B−6C+3A=5A−2B−6C` | — ／ ヒント 1 ― 例題1と同じ考え方 |
| b1.html | 77 | 1 | math | `…=(90−60)2+(69−60)2−{(89−60)2+(70−60)2} / 40 の続き行` | p5（964行付近） |
| cplx-shomatsu.html | 76 | 3 | math | `(x−3)(x2+2x)+a(x−3)=(x−3)(x2+2x+a)=0` | panel-A7-1 ／ ヒント 1 ― a を含む項と含まない項に分ける |
| shiki-1.html | 74 | 12 | math | `(1)=(3+1)x2+(2−7)x+(−5−1)=4x2−5x−6 ほか、練習7の選択肢ボタン4つ` | prob-ex3／qz-ren7-1 |
| cplx-12.html | 73 | 1 | math | `αβγ+(αβ+βγ+γα)+(α+β+γ)+1=−2+1+3+1` | panel-hattenren1-2 ／ ヒント 1 ― 展開して整理する |
| calc-17.html | 72 | 3 | math | `S=∫12{(x2+x+1)−(12)x2}dx=∫12((12)x2+x+1)dx` | prob-ren37 ／ 解答 |
| calc-koshiki3.html | 67 | 1 | math | `∫αβ(x−α)m(β−x)ndx=(β−α)(m+n+1)×(m!)(n!)(m+n+1!)` | — ／ この項のポイント ― 公式の総まとめ |
| shiki-3.html | 63 | 3 | math | `(1)x2+6x+8=x2+(2+4)x+2⋅4=(x+2)(x+4)` | prob-ex16 ／ ヒント 1 ― (1) は積が 8、和が 6 の |
| trig-2.html | 56 | 1 | math | `sin3θ−cos3θ=(sinθ−cosθ)(sin2θ+sinθcosθ+cos2θ)` | panel-ouyou1-2 ／ ヒント 1 ― 因数分解の公式を使う |
| fig-10.html | 47 | 1 | math | `k(x2+y2−5)+(x2+y2−6x−2y+5)=0……③` | prob-rei1 ／ ヒント 1 ― ③の形でおく |
| proof-7.html | 47 | 1 | math | `=(a2−b2)+c(a−b)=(a−b)(a+b)+c(a−b)` | panel-ren24-1 ／ ヒント 1 ― 差を因数分解する見方 |
| space-shomatsu.html | 46 | 3 | math | `BP2=(x−2)2+(0−3)2+(0−4)2=(x−2)2+25` | panel-s5-1 ／ ヒント 1 ― P の座標を文字でおく |
| proof-4.html | 46 | 2 | math | `(x2−x+2)(2x+7)+(x−10)=2x3+5x2−2x+4` | panel-ren12-3 ／ ヒント 1 ― 筆算の進め方 |
| b6.html | 45 | 1 | math | `f′(−1)=3⋅(−1)2+2a⋅(−1)+b=3−2a+bf′(−1)` | s1 |
| cplx-6.html | 43 | 2 | math（block） | `2x2−2x−1=2(x−(1+√3)/2)(x−(1−√3)/2) ほか1式` | prob-reidai6 |
| shugo-shomatsu.html | 40 | 1 | math | `m2+n2=4k2+(4l2+4l+1)=2(2k2+2l2+2l)+1` | prob-B8 ／ ヒント 1 ― 教科書のヒントを使う |
| niji-7.html | 33 | 1 | table | `D=b2−4acD>0D=0D<0 x 軸との位置関係異なる 2 点で交わる接する共有点をもたな` | — |
| shiki-hoshu.html | 33 | 1 | math | `=(23+2)(3−2)=6−26+6−2` | panel-ho7-4 ／ ヒント 1 ― 分母の符号を変えた式を掛ける |
| proof-8.html | 33 | 1 | math | `(1+x)2−(1+2x)2=(1+2x+x2)−(1+2x)` | prob-ren31 ／ ヒント 1 ― 両辺の平方の差を考える |
| proof-2.html | 32 | 2 | math | `nC0+nC1(−1)+nC2(−1)2+……+nCn(−1)n` | prob-ren10 ／ ヒント 1 ― ① に代入する値を考える |
| calc-5.html | 31 | 1 | math | `(x+h)n=xn+nxn−1h+{n(n−1)2}xn−2h2+…+hn` | prob-kenkyu ／ ステップ 1 ― 導関数の定義に当てはめる |
| calc-hoshu.html | 30 | 2 | math | `(−2)3−6(−2)+2=−22+62+2=` | panel-q4-1 ／ 解答 (1) |
| shiki-4.html | 30 | 1 | math | `a2+(●+▲)a+●▲=(a+●)(a+▲)` | prob-ken-ex1 ／ ヒント 1 ― a について降べきの順に整理する |
| proof-1.html | 30 | 1 | math | `{a+(−b)}3=a3+3a2(−b)+3a(−b)2+(−b)3` | — |
| trial-ia-6.html | 29 | 3 | math | `−(1+2)−{−(2+3)}+{−(3+2)}` | — ／ ヒント 1 ― まず各項を簡単な形に直す |
| iibc2024-4.html | 27 | 1 | span | `650（a の和）+1020（b の和)−2×340(共通）` | viz-3 |
| cplx-hoshu.html | 25 | 2 | math（block） | `P(−1)=1−a+b, P(3)=9+3a+b` | panel-ho5-1 |
| keiryo-shomatsu.html | 22 | 1 | math | `BD2=12+32−2⋅1⋅3⋅cos(180°−θ)=10+6cosθ` | panel-B6-1 ／ ヒント 1 ― 教科書のヒントのとおり、BD2を |
| proof-6.html | 22 | 2 | math | `(x−3)(ax+b)+c=ax2+(b−3a)x+(−3b+c)` | prob-ren20 ／ ヒント 1 ― 右辺を整理する |
| cplx-8.html | 20 | 2 | math | `P(−1)=2⋅(−1)3+5a⋅(−1)2+a⋅(−1)+1` | prob-ren20 ／ ヒント1―P(−1)=−5とする |
| cplx-9.html | 18 | 2 | math（block） | `x3−4x2+x+6=(x+1)(x−2)(x−3) ほか1式` | prob-ex14 |
| keiryo-4.html | 17 | 1 | math（block） | `2A+2D=360°, sinD=sin(180°−A)` | prob-ana3 |
| niji-9.html | 16 | 1 | math | `(m+1)(m−2)<0m2−m−2=(m+1)(m−2)` | prob-oyo5 ／ ヒント 1 ― 「常に正」と読み替える |
| calc-15.html | 15 | 6 | math | `∫ab{f(x)±g(x)}dx=∫abf(x)dx±∫abg(x)dx` | — ／ この項のポイント |
| space-hoshu.html | 14 | 2 | math | `sa→+tb→+uc→=(s−2t+2u,−2s+t−3u,3s+u)` | — ／ ヒント 1 ― sa→+tb→+uc→ を成分で |
| fig-shomatsu.html | 13 | 1 | math | `y=(x−a)2−a2+a2+a+3=(x−a)2+a+3` | panel-B11-1 ／ ヒント 1 ― 平方完成する |
| shiki-6.html | 12 | 2 | math | `8+215=(5+3)+25⋅3=5+3` | panel-hat6-ex1-1 ／ ヒント 1 ― 和が 8、積が 15 の 2 数 |
| fig-7.html | 7 | 1 | span | `教科書 p.87` | — |
| shugo-2.html | 6 | 1 | math | `少なくとも一方は偶数 ⇔ m は偶数 または n は偶数` | prob-re14 |
| space-6.html | 5 | 1 | math | `(x−0)2+(y−3)2+(z−(−1))2=(17)2` | — ／ ヒント 1 ― 中心と半径が何かを考える |
| niji-3.html | 2 | 1 | math | `x2+bx=(x+b2)2−(b2)2x2+4x=(x+2)2−22` | panel-ex5-1 ／ ヒント 1 ― x の係数の半分を見る |
| calc-18.html | 1 | 1 | math（block） | `∫(4x3+6x2+3)dx=x4+2x3+3x+C` | panel-ren1a |
| iibc2024-2.html | 1 | 2 | math | `log10(55·2n)=log1055+n·log102=1.7404+0.3010n` | p3 |
| keiryo-5.html | 1 | 1 | math | `2+(4−23)−4=2−23=−2(3−1)` | prob-ken-ren1 ／ ヒント 1 ― 最大の辺を見つける |

### 深刻度の考え方

- **中（表示崩れ）**：次の4ページ
  - trial-ia-3（25式）、trial-ia-2（23式）
    - ヒント1の「一行で展開・因数分解する式」が 400〜720px に達する
    - 画面の倍近い横スクロールが生じる
  - b2025-3：ヒント2の block 数式。math の箱（342px）に入りきらず、中身が 621px まで出る
  - iibc2024-8：**問題文そのもの**（463行・482行付近の P(x)・Q(x) の式）
    - ステップを開かなくても見える位置で、178px はみ出す
- **軽微（表示崩れ）**：残り44ページ
  - ほとんどはヒント・解答内の長い一行式で、1〜90px のはみ出し
  - fig-7 は `.pno`「教科書 p.87」のスパン、iibc2024-4 は可視化の注記スパン、niji-7 は判別式の比較表（table.comp）が原因

### 修正案（実装していない）

- integ-18 などで使った `.chain`（chainv）方式で、等号ごとに改行する
  - 対象：trial-ia-1〜3・6、shiki-1・3、cplx-12・shomatsu、calc-17、proof 系など
- b2025-3・cplx-6・cplx-9・cplx-hoshu・calc-18・keiryo-4
  - block 数式が math の箱の外へ出ている
  - 式の分割、または該当 math 要素への `overflow-x:auto` を検討する
- iibc2024-8：問題文なので、`{ }` の手前で改行するか、狭幅用の版（mq-narrow）を用意する
- niji-7 の表：表を横スクロール容器（overflow-x:auto）に入れる

### 補足

- 監査#2 では計測条件が異なっていた（全ヒント展開後、scrollWidth − innerWidth）
- 監査#2 で40px以下として挙げたページは、今回は値が変わっている。例：fig-7 37→7、trig-2 26→56、cplx-12 25→73
  - 強制表示では解答・全タブ・全パネルが同時に表示されるので、条件が異なる
  - そのため、数値は直接比較できない

## 6. 答えのスポットチェック【検算】

- 抽出方法：乱数シード `20261217` で、各シリーズから3ページを選んだ
- 確認方法：各ページの練習・例題を解き直した。微分・積分は sympy でも確認した
- 結果：**不一致 0**

| シリーズ | ページ：確認した問題 → 一致した答え |
|---|---|
| seq | seq-10 練習39・40(1)：3n−1、2ⁿ⁻¹、(3ⁿ−1)/2 ／ seq-7 練習30(1)：(2/3)n(n+1)(2n+1) ／ seq-3 練習10(1)：60 |
| life | life-4 練習11(1)：a₁=0.7a+0.4b、b₁=0.3a+0.6b ／ life-1 練習1：約1134 kg ／ life-2 練習4(3)：215円・330個・54450円 |
| case | case-6 練習36：1/6、1/4 ／ case-2 例題1：33・67・6・47、練習3：25・75・8・33 ／ case-1 練習4(1)：A⊂B |
| zukei | zukei-5 練習12(1)：BP:PC=3:1 ／ zukei-10 練習26：AB=6（内接、図とも一致） ／ zukei-11 練習31：√(ab) の作図 |
| func | func-3 練習2：定義域・値域 ／ func-5 練習4：共有点 (2,1),(−2,−3) ほか3組と不等式3題 ／ func-4 練習3：漸近線 x≠−1,y≠3 ほか2題 |
| lim | lim-5：∞、0、振動、0 ／ lim-6：1、∞、0 と r の場合分け ／ lim-17：0、1、0；0、0、0 |
| diff | diff-hoshu：y′=12x³+6x²−10x+2（sympy）、√(4−x²)、1/√(1−x²) の導関数 ／ diff-16：媒介変数 1/(2t)、−cos/sin、−2cos/(3sin) ／ diff-12：2e^(2x)、−2xe^(−x²)、3ˣlog3、−3·2^(−3x)log2、eˣ(x+1)、aˣ{2+(2x−1)log a} |
| diffapp | diffapp-5 練習(1)〜(3)：増減（x−eˣ、x−log x、x+sin x） ／ diffapp-7：x=1 で極小値0、x=−4/3 で極大値 4√6/9、x=0 で極小値0 ／ diffapp-1：接線 y=3x−1、極小値2・極大値6 |
| integ | integ-17 練習30・31：1/3、15/8−2log2、14/3、125/6、例題 9/2 ／ integ-16 練習28・29：1、14/3、2−√2/2 ／ integ-15 練習1：(1/2)eˣ(sin x∓cos x)+C |
| trial-ia | trial-ia-14 問題103(1)〜(6)：逆・対偶・裏の真偽 ／ trial-ia-9 問題66：②、問題67(1)〜(7) ／ trial-ia-3 問題25(1)〜(4)：因数分解 |

## 7. 図の整合【機械＋目視】

- 確認方法
  - svgpathtools で、全 SVG（1718個）を調べた
  - 対象：半径 1.5〜7 の塗り付き circle（印付き点）3924個
  - 各点について、同じ SVG 内の line／path／polyline／circle／ellipse との最短距離を計算した
  - 2px を超えるものを抽出した（transform 付きの2個は対象外）
- 結果：**曲線・直線上にあるべき点のずれ：0件**
  - 抽出された462点はすべて、もともと線上にない点だった（目視で分類）
    - さいころの目（case-6〜8）、散布図の点（life／data／stats／hyogen）、図形数の点（seq-hoshu）
    - 角の印（zukei-2・4・9・hoshu・shomatsu）、円の中心（zukei-8・10・shomatsu、fig-7・12）、焦点（curve-4、±√5）
    - 樹形図の節点、数直線の目盛り
    - JS で描画する動的グラフ（静的な曲線がないもの：expo-4、expo-hoshu、calc-hoshu、b2、b3、b6、ia2024-2、hyogen-7）
  - 新規シリーズ（func／lim／diff／diffapp／integ／trial-ia）の図で抽出された点は0
- 座標を直接検証したもの
  - zukei-9：交点 A(60.7,124.6) が円上と直線 PB 上の両方にある
  - zukei-shomatsu：円 O′ が O を通る（中心間距離 75＝半径 75）

## 8. 監査#2 指摘の再発確認

すべて【機械】で確認した。

| 監査#2 の指摘 | 今回 |
|---|---|
| b2024-3 の根号欠落 | 解消（msqrt 8箇所、「√6≒2.45」） |
| expo-10 の log 0.7903 | 解消（0.7910） |
| shugo-3／shugo-shomatsu の mrow 直下の文字 | 再発 0（全ファイル） |
| 子要素3つの msup（niji-6／9／hoshu、expo-shomatsu） | 再発 0（子要素数の不正は全体で 0） |
| fig の距離公式の括弧なし底 | 再発 0（括弧なしの複合底 0） |
| TeX 残り（`log_a`、`^`、`{d_n}`） | 再発 0 |
| figbox の max-width 欠落 | 再発 0 |
| mathml-pilot-area.html | 削除済み |
| calc.html の sekibun-hasamu カード | 追加済み |
| fig-9〜12 タイトル、cplx-4／data-6 タイトル、niji 番号、「教科書 教科書」 | 解消 |
| 40px 超の横はみ出し13ページ（b2024-7、data-1〜5、cplx-4、seisu-8・9、trig-6、shiki-shomatsu、keiryo-3、expo-3） | すべて超過なし（今回の強制表示条件でも scrollWidth 390） |
| ul／ol 直下の li 以外の要素（84箇所） | 0箇所 |
| expo のチェーン順（expo-5 → expo-hoshu → expo-6、expo-11 → expo-shomatsu） | 変化なし（監査#2 のまま。新規の不具合ではない） |

## 付記：既知・意図的として扱ったもの（指摘していない）

- 分割括弧、曖昧な `|`
- shiken-hani.html の常時未リンク
- 空 mrow 底の msup で崩れないもの
- sekibun-hasamu の全画面幅
- 要素の右端が出ていても、ページ全体の scrollWidth が収まっているもの
