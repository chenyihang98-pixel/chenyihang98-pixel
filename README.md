<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Yihang Chen" width="100%">
</picture>

立命館大学大学院 情報理工学研究科の Yihang Chen です。

アイデアを、実際に使えるツールにするのが好きです。<br>
現在は、AI エージェントや AI アプリケーションの個人開発に取り組んでいます。Anthropic と OpenAI が公開している仕様を参考に、自作の Agent Skills の開発・更新も続けています。今は doc2site というスキルを公開しており、今後も更新していきます。

開発するときは、機能をどう組み合わせるか、どうすればもっと使いやすくなるかを考え、実際に使って見つかった問題をもとに改善を重ねています。学ぶ中で身についた LLM の基礎知識は、技術記事にまとめて公開しています。

<br>

## スキル・語学

- **使用技術**　Python / TypeScript / PyTorch / React / Electron / three.js / LangGraph
- **ツール**　　GitHub / PyCharm / VS Code / Unity / Ollama / Claude Code / Codex
- **語学**　　　中国語（母語）/ 日本語

<br>

## 主な開発経験

### 生成AIを活用した3D制作支援ツールとブラウザーゲームの開発

- **プロジェクト名**　[Modelwright](https://github.com/chenyihang98-pixel/Modelwright) / [mw-playground](https://github.com/chenyihang98-pixel/mw-playground)
- **使用技術**　TypeScript / React / Electron / three.js / LangGraph / Ollama / Zod / Vite / Node.js
- **開発の目的・きっかけ**　AIで生成した3Dモデルは、ポリゴン数が多すぎたり、LODやコライダーが設定されていなかったりするため、そのままではゲーム開発に利用できないことが多くあります。また、生成後の最適化やUnityへの取り込みにも個別の作業が必要です。そこで、3Dモデルの生成から最適化、Unityへの導入までの工程を一つにまとめ、生成したモデルをゲーム開発に取り入れやすくするツール「Modelwright」を開発しました。さらに、Modelwrightで生成した3Dキャラクターを実際に動かして確かめる場所として、ブラウザー上でプレイできる3Dゲーム「mw-playground」を開発しました。ゲームのステージを毎回手作業で作成する負担を減らすため、自然言語による指示からステージを生成する機能も追加しました。
- **内容**
  - **Modelwright**　画像またはテキストから3Dモデルを生成し、ゲーム開発で利用できる状態まで加工できるWindows向けデスクトップアプリです。主な機能は以下のとおりです。
    - **3Dモデル生成**：画像やテキストからAIを利用して3Dモデルを生成。Tripo、Meshyなど複数の生成サービスに対応。
    - **モデルの最適化**：ポリゴン削減、LOD・コライダーの作成、サイズやピボットの調整を自動化。
    - **リギング・モーション付与**：キャラクターに骨格を設定し、歩行・走行・ジャンプなどの動作を追加。
    - **Unityとの連携**：生成・加工したモデルをワンクリックでUnityに送信し、マテリアルやプレハブなどを自動設定。
    - **アセット管理**：生成したモデルの保存・検索・バージョン管理に加え、複数モデルの一括処理にも対応。
  - **mw-playground**　Modelwrightで生成した3Dキャラクターを読み込み、主人公・仲間・守衛として使用できるブラウザーゲームです。プレイヤーは制限時間内に宝石を集めながら、巡回する守衛を避けてステージをクリアします。主な機能は以下のとおりです。
    - **3Dキャラクターの読み込み**：GLBなどの3Dモデルを読み込み、主人公・仲間・守衛としてゲーム内で使用できます。
    - **ステージ生成**：あらかじめ用意したステージに加え、ランダム生成や自然言語によるステージ生成に対応。
    - **LLMを活用したレベル工房**：ローカルLLMとLangGraphを利用し、ユーザーの自然言語による指示をJSON形式のステージ仕様書に変換。プログラムによる配置の生成・検証を経て、プレビューで確認したステージを保存できます。
    - **多言語対応**：日本語・英語・中国語の3言語に対応。
- **成果**　Modelwrightは、Windows向けに無料公開し、日本語・英語・中国語の3言語に対応しています。現在も継続的に更新しています。mw-playgroundは、ブラウザーで遊べるゲームとして実装し、ソースコードをMIT Licenseで公開しています。自然言語によるステージ生成から検証・プレビュー・保存までを実装し、確認した配置のまま保存して、後から再び遊べるようにしました。
- **リンク**　Modelwright：[GitHub Repository](https://github.com/chenyihang98-pixel/Modelwright) · [デモ動画](https://youtu.be/fLYk25TaxHo)　/　mw-playground：[GitHub Repository](https://github.com/chenyihang98-pixel/mw-playground) · [デモ動画](https://youtu.be/4zSBDaET-JA)

### AIエージェント向けスキルの開発

- **プロジェクト名**　[agent-skills](https://github.com/chenyihang98-pixel/agent-skills)（自作のAIエージェント向けスキルをまとめたリポジトリです。ここでは、最初に開発・公開したスキル「doc2site」を紹介します。）
- **使用技術**　Agent Skills（SKILL.md）/ Python / HTML / CSS / JavaScript / Markdown / JSON
- **開発の目的・きっかけ**　学習内容の復習や振り返りのために、自分の文書を閲覧用のWebページにまとめる作業をAIエージェントに依頼してきました。しかし、そのたびに一から指示を出し、求める仕上がりになるまで修正を繰り返す必要がありました。そこで、作業の手順や工夫をスキルとしてまとめ、エージェントが再利用できるようにすることで、指示の手間を減らし、生成結果の品質を安定させたいと考えました。
- **内容**　AIエージェント向けの自作スキルをまとめるリポジトリ「agent-skills」を作成し、最初のスキルとして「doc2site」を開発しました。doc2siteは、PDF、Word、Markdown、またはチャットに貼り付けたテキストを、原文を維持しながら、オフラインで閲覧できる1ページのWebサイトに変換するスキルです。目次の自動生成、全文検索、キーワードによる関連箇所へのジャンプ、数式の表示などに対応しており、複数の資料をまとめて閲覧・検索できます。<br>
  **特に取り組んだ点**
  1. **エージェントとスクリプトの役割分担**<br>
     文書の構成整理やキーワードの選定はエージェントに任せ、Webページの生成はPythonスクリプトで行う設計にしました。同じ構成データからは常に同じページを生成できます。
  2. **原文との照合**<br>
     エージェントによる意図しない文章の変更や省略を防ぐため、Markdownやテキストファイルでは、整理後の文章を原文と照合し、内容や順序に差異があれば生成を中止する仕組みを実装しました。
  3. **公開仕様への準拠**<br>
     公開されているAgent Skillsの仕様に沿って開発し、Claude CodeとCodexのどちらにも導入できるようにしました。
  4. **異なるLLMを用いた動作検証**<br>
     ClaudeとGPTを用いて、日本語・英語・中国語のサンプル文書をそれぞれWebページに変換し、生成結果を比較しました。サイト名や目次の見出しにはモデルによる違いが見られた一方で、いずれの言語でも記事の本文が一致することを確認しました。
- **成果**　MIT Licenseで公開しており、Claude CodeとCodexのどちらにも導入して利用できます。自分でも、まとまった量の資料を読むときに利用しています。たとえば、LLMの基礎を解説した技術記事の中国語版7本を1ページの閲覧サイトにまとめたほか、企業11社について調べた情報を、会社ごとに整理した1つのサイトにまとめています。目次と全文検索で必要な箇所をすぐに確認できるため、短い時間で全体を把握できます。また、日本語・英語・中国語の3言語で、ClaudeとGPTがそれぞれ生成したデモサイトを公開しています。
- **リンク**　[agent-skills](https://github.com/chenyihang98-pixel/agent-skills) · [doc2site](https://github.com/chenyihang98-pixel/agent-skills/blob/main/plugins/doc2site/README.ja.md)
- **デモ**　Qiitaで公開しているLLMの解説記事7本を入力として、doc2siteで生成した閲覧サイトです。
  - [LLM アプリケーション開発の基礎（Claudeで生成）](https://chenyihang98-pixel.github.io/agent-skills/doc2site/ja/claude/)
  - [LLM と周辺技術（GPTで生成）](https://chenyihang98-pixel.github.io/agent-skills/doc2site/ja/gpt/)

<br>

## 技術記事

### LLMの基礎概念を解説する記事

- **概要**　LLM、トークン、コンテキスト、RAG、プロンプト、MCP、AIエージェントをテーマに、1本ずつ解説した記事です。現在7本をQiitaで公開しており、今後も追加していきます。
- **中国語版**　GitHubで公開しています。記事を1ページにまとめた閲覧サイトも用意しており、このサイトは上記のdoc2siteで生成しています。
- **リンク**　[Qiita（記事一覧）](https://qiita.com/CHEN98/stocks/4f9c47a632be1413f378) · [中国語版（GitHub）](https://github.com/chenyihang98-pixel/blog) · [閲覧サイト（中国語）](https://chenyihang98-pixel.github.io/blog/llm/)

<br>

## 研究経験・論文

### 視覚基盤モデルSAMのパラメータ効率的ファインチューニング（ReliefSAM）

- **研究背景**　修士課程では、視覚基盤モデルのパラメータ効率的ファインチューニング（PEFT）を研究しています。保存されている歴史写真から浮き彫りの人物領域を抽出し、文化遺産の調査・研究を支援することを目指しています。人物と背景が同じ石材でできているため、色や質感だけでは区別しにくく、浅い凹凸や不明瞭な輪郭を捉えることが課題です。実際、SAMをそのまま用いると、ボックスプロンプトを与えてもIoUは71.98%にとどまります。
- **内容**　まずSAMの画像エンコーダを固定したまま、AdapterとLoRAによるPEFTを比較しました。どちらもIoUは約91%まで向上しましたが、そこで頭打ちとなりました。二つの手法で同程度の結果となったことを受け、奥行きや輪郭の手がかりを明示的に取り入れることで、さらに性能を改善できるのではないかと考えました。そこで、同じ写真から推定した奥行きと輪郭という幾何情報を、クロスアテンションでエンコーダに組み込む手法「ReliefSAM」を提案しました。奥行きだけでは見落としが増え、輪郭だけでは誤検出が増えますが、両方を組み合わせると互いの偏りが打ち消されます。その結果、IoUは91.78%、Diceは95.65%に達し、本研究で比較した、RGB画像のみを用いるファインチューニング手法を上回りました。
- **担当内容**　研究課題の設定から、手法の検討・実装、データの作成、実験・評価、論文執筆まで一貫して担当しました。
- **使用技術**　Python / SAM / PEFT（Adapter・LoRA）/ Cross-Attention / Depth Estimation / Edge Prior / Semantic Segmentation
- **論文**　[ReliefSAM: A Geometry-Augmented Multi-prior Adapter for Bas-Relief Segmentation](https://doi.org/10.1007/978-3-032-37211-6_24)
- **掲載**　ECCV 2026（筆頭著者）

### 大阪湾周辺における渦分布の可視化

- **研究背景**　津波で生じる渦は、船舶や沿岸の施設に被害を与えることがあります。しかし、従来の渦度に基づく手法では流速の大きい領域が強調されるため、狭い海峡や沿岸部の小さな渦を捉えにくいという課題があります。
- **内容**　大阪湾の海洋シミュレーションデータを対象に、速度ベクトルを正規化して向きの変化だけに着目し、主成分分析（PCA）で渦の強さを求める手法を提案しました。南海トラフ地震を想定した津波のデータに適用し、正規化しない場合には見えにくかった海峡や浅い海域の渦を可視化できることを確認しました。
- **使用技術**　Python / NumPy / PCA / SPBR
- **論文**　[Visualization of Vortex Distribution Near Osaka Bay Based on Normalized Velocity Vectors](https://drive.google.com/file/d/1AmPktaKRS72pKphK9mitxr7aWvoUdMOW/view)
- **発表**　JSST 2025（2025年9月、青森、口頭発表、筆頭著者）· [大会プログラム](https://jsst-conf.jp/2025/wp-content/uploads/2025/09/Final_Program_v7.pdf#page=6)

<br>

## AIエージェント開発の実践

mw-playground の「レベル工房」では、自然言語による指示をステージ生成につなげるため、次の4つの仕組みを実装しました。

1. **構造化出力**<br>
   LLM にはステージの仕様書だけを JSON 形式で生成させ、座標や配置はプログラム側で生成・検証することで、出力の範囲を制御する
2. **ツール呼び出し**<br>
   モデルが必要に応じて読み取り専用の名簿ツールを呼び出し、ユーザーが選択したキャラクターと使用可能な役割を取得する
3. **差し戻しと修正**<br>
   仕様書がゲームのルールに違反した場合、問題の内容と理由をモデルに返し、最大2回まで修正させる
4. **Human-in-the-loop**<br>
   ステージの生成後にプレビューで処理を一時停止し、ユーザーが確認・確定したものだけを保存する。確定時にはモデルを再度呼び出さず、プレビューと同じ配置を保存する

詳しくは [レベル工房のしくみ](https://github.com/chenyihang98-pixel/mw-playground/blob/main/docs/how-it-works.md) に書きました。

<br>

## 連絡先

- **メール**　chenyihang98@gmail.com

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
  <img src="assets/footer-light.svg" alt="" width="100%">
</picture>
