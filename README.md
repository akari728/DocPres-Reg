# DocPres-Reg プロンプト集

論文「規制文書からのスライド自動生成：忠実性と網羅性の観点から」の実験で使用したプロンプトを掲載します．実行時の入力はプレースホルダーに置き換え，補足の言い回しと重複する列挙を整えています．

## スライド生成

- **DocPres-Reg（提案手法）**
  - [原文書の階層要約＋RegPrompt](prompts/docpres-reg/birds-eye-view.txt)
  - [スライドアウトラインの生成](prompts/docpres-reg/outline-generation.txt)
  - [参照するセクション要約の選択（FocusPrompt）](prompts/docpres-reg/mapping-slides-to-sections.txt)
  - スライドテキストの生成
    - [スライドタイトルの生成](prompts/docpres-reg/slide-title-generation.txt)
    - [スライド本文の生成＋RegPrompt](prompts/docpres-reg/slide-text-generation.txt)
  - [図表の割当（Qwen3-VL-Reranker-2B）](prompts/docpres-reg/figure-assignment.txt)

  論文の第3.2節では，階層要約と本文生成で規制情報の保持を促す指示をRegPromptとして説明しています．実験では5つのテキスト生成プロンプトの冒頭に「規制文書向け注意」を置きました．この掲載版では，各工程の作業説明の後に置いています．

- **GPT-Cons**
  - [スライド生成](prompts/gpt-cons/slide-generation.txt)
    - 文書を読み取ってスライドに構成する手順は，DocPresのGPT-Consに由来します．箇条書きの長さは日本語向けに調整しています．[DocPres 表8](https://aclanthology.org/2024.inlg-main.18.pdf#page=8)
- **DocPres-JA**
  - [原文書の階層要約](prompts/docpres-ja/birds-eye-view.txt)
  - [スライドアウトラインの生成](prompts/docpres-ja/outline-generation.txt)
  - [参照するセクション要約の選択](prompts/docpres-ja/mapping-slides-to-sections.txt)
  - [スライド本文の生成](prompts/docpres-ja/slide-text-generation.txt)

  見出しの選択，見出しと素材の対応付け，見出しに沿った本文生成の指示はDocPresに由来します．見出しと箇条書きの長さは日本語スライド向けに調整しています．[DocPres 表3〜5](https://aclanthology.org/2024.inlg-main.18.pdf#page=7)

- **商用ツール（Gemini Notebook・Gamma）**
  - [スライド生成](prompts/commercial/slide-generation.txt)

DocPres-JAとDocPres-Regのスライド本文の生成では，APIの出力形式に `bullets`（文字列1〜7件）を指定する設定も使いました．

## 評価

- **一般的なスライド品質評価**
  - [5項目と総合点の採点](prompts/evaluation/slide-quality-5-axis.txt)
    - DocPresのLLM-Evalで挙げられた観点をもとに，5項目とデッキ全体の総合点を1〜5点で採点します．LLMは同じ応答で5項目を `scores`，総合点を `overall` として返します．論文の表4は `overall.score` の文書平均です．[DocPres 表9](https://aclanthology.org/2024.inlg-main.18.pdf#page=8)
- **忠実性・網羅性に基づく評価**
  - [ナゲットの抽出（参照・生成スライド共通）](prompts/evaluation/nugget-extraction.txt)
    - 情報を短い単位に分けて重複を避ける指示はAutoNuggetizerに由来します．本研究では参照・生成スライドの各ページから，規制上の条件や例外を保った短い日本語の命題を抽出します．抽出する情報は重要度で絞りません．[AutoNuggetizer 図1](https://cs.uwaterloo.ca/~jimmylin/publications/3726302.3730090.pdf#page=4)
  - [包含判定](prompts/evaluation/nugget-support.txt)
    - 完全支持・部分支持・不支持の3種類と，入力順に1件ずつラベルを付ける指示はAutoNuggetizerに由来します．本研究では規制上の主体，条件，例外などを照合する基準を加えました．集計では完全支持を1，部分支持と不支持を0とします．[AutoNuggetizer 図3](https://cs.uwaterloo.ca/~jimmylin/publications/3726302.3730090.pdf#page=5)
  - 情報の種類別の網羅性
    - [参照ナゲットへの情報の種類の付与](prompts/evaluation/nugget-classification.txt)
