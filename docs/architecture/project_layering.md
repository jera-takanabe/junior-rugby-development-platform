# Project Layering

## 1. 本資料の目的

本資料は、ジュニアラグビー育成統合プラットフォームの階層構造を定義する。

現行の `Togo-physical-training` では、単一アスリート向けのフィジカル測定・分析に焦点を当てていた。新規プロジェクトでは、これをより広い統合プロジェクトの一部として位置づけ直す。

## 2. 全体構造

```text
Junior Rugby Development Integrated Project
│
├─ A. Requirements / Scope
│
├─ B. Reference & Assessment Model
│
├─ C. Physical Domain
│
├─ D. Body Composition / Growth Domain
│
├─ E. Mobility / Flexibility Domain
│
├─ F. Movement Quality Domain
│
├─ G. Rugby Skill Domain
│
├─ H. Tactical / Cognitive Domain
│
├─ I. Mental Domain
│
├─ J. Lifestyle / Nutrition / Recovery Domain
│
├─ K. Injury / Condition Domain
│
└─ L. Data Platform / Dashboard / Operation
```

## 3. TOPレベル: 統合プロジェクト

TOPレベルでは、ジュニアラグビー選手の長期育成を支援する統合プロジェクト全体を扱う。

目的は、フィジカル測定だけではなく、体組成、動作品質、スキル、戦術、認知、メンタル、生活、栄養、怪我、コンディションを含めて、長期育成に必要な情報を段階的に統合することである。

## 4. 横断レイヤー

### 4.1 Requirements / Scope

プロジェクトの目的、対象範囲、非対象範囲、フェーズを定義する。

主な問い:

- 何を実現したいのか
- 誰のためのシステムか
- 現時点で何を対象にするか
- 将来何を対象にするか
- あえて対象外にするものは何か

### 4.2 Reference & Assessment Model

世界標準・研究標準と、本プロジェクト独自評価モデルの関係を定義する。

主な問い:

- 世界のラグビー研究では何が測定されているか
- 標準分類と本プロジェクトの独自軸はどう対応するか
- 独自性はどこにあるか
- どの領域を現時点で評価し、どの領域を将来扱うか

### 4.3 Benchmark / Evidence Layer

外部基準データを管理する。

主な区分:

- primary_reference
- secondary_reference
- proxy_reference
- estimated_internal
- do_not_score

### 4.4 Operation / Decision Layer

測定結果をどのように育成判断へつなげるかを定義する。

基本ループ:

```text
測定 → 解釈 → 判断 → 介入 → 再測定
```

## 5. 育成ドメイン

### 5.1 Physical Domain

現在の中核領域。

- Speed
- Power
- Elastic
- COD
- Upper
- Endurance

### 5.2 Body Composition / Growth Domain

体格、体組成、成長段階を扱う。

- 身長
- 体重
- 体脂肪率
- 骨格筋量
- 除脂肪量
- 成長速度
- PHV推定

### 5.3 Mobility / Flexibility Domain

可動域と柔軟性を扱う。

- 足首背屈
- 股関節
- ハムストリングス
- 大腿四頭筋
- 胸椎
- 肩関節

### 5.4 Movement Quality Domain

動作品質を扱う。

- スプリントフォーム
- 接地
- 姿勢
- ジャンプ着地
- CODの減速・切り返し
- タックル姿勢

### 5.5 Rugby Skill Domain

ラグビースキルを扱う。

- パス
- キャッチ
- キック
- タックル
- ブレイクダウン
- ラック
- 1対1
- サポート

### 5.6 Tactical / Cognitive Domain

戦術理解と認知を扱う。

- ポジショニング
- スペース認知
- 判断速度
- 予測
- コミュニケーション
- ラグビーIQ

### 5.7 Mental Domain

心理・態度・継続性を扱う。

- 自信
- 集中
- 継続力
- 失敗耐性
- 競争心
- 自己管理
- 練習姿勢

### 5.8 Lifestyle / Nutrition / Recovery Domain

生活、栄養、回復を扱う。

- 睡眠
- 食事
- タンパク質
- 鉄
- カルシウム
- ビタミンD
- 疲労
- NEAT
- 練習負荷

### 5.9 Injury / Condition Domain

怪我、痛み、コンディションを扱う。

- 膝痛
- 足首痛
- オスグッド
- 疲労感
- 練習制限
- 医師の指示
- リハビリ状況

### 5.10 Data Platform / Dashboard / Operation

データ基盤と運用を扱う。

- raw data
- processed data
- analysis data
- dashboard
- video links
- decision logs
- DB化
- アプリ化
- マルチアスリート
- マルチテナント

## 6. 現行プロジェクトの位置づけ

`Togo-physical-training` は、以下として位置づける。

```text
Phase 1: Single Athlete Physical Monitoring Prototype
```

これは、統合プロジェクトのうち、以下を実証したプロトタイプである。

- 単一アスリート
- フィジカル6軸
- 測定データ管理
- スコアリング
- ダッシュボード
- Decision Log
- GitHub Pages 運用

## 7. 新規プロジェクトの位置づけ

`junior-rugby-development-platform` は、以下を目指す。

```text
Next Generation Junior Rugby Development Platform
```

初期段階では、実装ではなく設計を重視する。

- 要求定義
- ドメインマップ
- 評価モデル
- ベンチマーク方針
- データモデル
- 移行方針

## 8. 設計原則

- 評価モデルと測定バッテリーを分ける
- 世界標準と独自モデルを分ける
- 現在の運用と将来構想を分ける
- 数値化する領域と観察ログに留める領域を分ける
- 既存プロジェクトを壊さない
- まずドキュメントで合意し、その後に実装する
