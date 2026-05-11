# Assessment Reference Model

## 1. 本資料の目的

本資料は、世界標準・研究標準の評価領域と、本プロジェクト独自の評価モデルの関係を整理する。

本プロジェクトでは、権威ある分類に必ずしも評価軸を一致させることは目的としない。ただし、世界のラグビー研究や育成現場で一般的に扱われる領域を網羅し、その上で本プロジェクトの独自性と現時点の実装範囲を明確にする。

## 2. 評価モデルの分離

本プロジェクトでは、以下の3つを分離する。

```text
1. Reference Model
   世界のラグビー研究・育成現場で用いられる評価領域

2. Project Assessment Model
   本プロジェクトで育成判断に使う独自評価モデル

3. Measurement Battery
   実際に現在測定するテスト項目
```

## 3. Reference Model

世界のラグビー研究・育成現場では、主に以下の領域が扱われる。

| 参照領域 | 内容 |
|---|---|
| Body Composition | 身長、体重、体脂肪、皮脂厚、除脂肪量 |
| Growth / Maturation | 年齢、成熟度、PHV、成長速度 |
| Muscular Strength | squat, bench press, IMTP, chin-up |
| Muscular Power | CMJ, vertical jump, broad jump |
| Reactive Strength | RSI, drop jump, pogo |
| Linear Speed | 5m, 10m, 20m, 30m, 40m sprint |
| Change of Direction | 505, 5-10-5, T-test |
| Aerobic Capacity | Yo-Yo, 30-15IFT, MAS, shuttle run |
| Anaerobic Capacity / RSA | repeated sprint, fatigue index |
| Mobility / Flexibility | 足首、股関節、肩、胸椎など |
| Movement Quality | 走動作、接地、着地、減速、切り返し |
| Rugby Skill | パス、キャッチ、キック、タックルなど |
| Tactical / Cognitive | 判断、予測、スペース認知、ラグビーIQ |
| Mental | 集中、自信、継続力、失敗耐性 |
| Lifestyle / Recovery | 睡眠、栄養、疲労、練習負荷 |
| Injury / Medical | 怪我、痛み、練習制限、医療メモ |

## 4. Project Assessment Model

現時点の本プロジェクトでは、フィジカル領域を以下の6軸で扱う。

| 独自評価軸 | 定義 | 参照領域との関係 |
|---|---|---|
| Speed | 直線スピード、加速、最高速度 | Linear Speed |
| Power | 爆発的出力、跳躍能力 | Muscular Power |
| Elastic | 接地、反発、ばね能力 | Reactive Strength / Muscular Power |
| COD | 減速、切り返し、方向転換 | Change of Direction |
| Upper | 上半身パワー、接触準備 | Muscular Strength / Upper-body Power |
| Endurance | 有酸素能力、反復努力能力 | Aerobic Capacity / Anaerobic Capacity |

## 5. 独自性

### 5.1 Elastic を独立軸にする

世界標準分類では、RSIやdrop jumpは Muscular Power に含まれることが多い。

本プロジェクトでは、以下を重視するため、Elastic を独立軸として扱う。

- 接地時間
- 反発
- ばね能力
- スプリント中の接地品質
- ジャンプとスプリントをつなぐ能力

これは標準分類を否定するものではなく、育成判断上の独自分解である。

### 5.2 Body Composition をレーダー軸外に置く

体組成は重要だが、レーダー6軸には含めない。

理由:

- 体重や体脂肪は単純に高い・低いで優劣を決められない
- ポジションや成長段階によって意味が変わる
- 測定値の解釈に使う背景データとして扱う方が適切である

### 5.3 Decision Log を重視する

本プロジェクトでは、測定値そのものよりも、測定値に基づく育成判断を重視する。

```text
測定 → 解釈 → 判断 → 介入 → 再測定
```

このループを継続的に記録する点を、本プロジェクトの重要な特徴とする。

### 5.4 個人内成長と外部基準を分けて扱う

本プロジェクトでは、以下を分ける。

- 本人の過去と比べた変化
- 外部基準との比較
- 成長段階による自然な変化
- トレーニング介入による変化
- 測定条件による誤差

## 6. Measurement Battery

現時点で実施可能な測定項目は以下である。

| 評価軸 | 現在の測定項目 |
|---|---|
| Speed | 10m sprint, 30m sprint, fly区間 |
| Power | CMJ, standing long jump |
| Elastic | RSI, drop jump, pogo観察 |
| COD | 5-10-5 |
| Upper | Medicine Ball Throw |
| Endurance | Yo-Yo IR1, RSA |

現在の測定バッテリーは、世界標準を完全に再現するものではない。

家庭・地域クラブ・中学生年代で継続可能な測定を優先し、安全性、再現性、測定負荷、継続性を考慮して選定する。

## 7. データ階層

外部基準データは、以下の階層で扱う。

| 区分 | 意味 |
|---|---|
| primary_reference | 同競技、同性別、近い年齢、測定方法が明確なデータ |
| secondary_reference | 年齢やレベルは近いが完全一致ではないデータ |
| proxy_reference | 他国、他競技、上位年代などの補助データ |
| estimated_internal | データ不足を補うための内部推定値 |
| do_not_score | 記録するがスコア化しないデータ |

## 8. 年代区分

今後の評価では、以下の年代区分を基本とする。

| 年代 | 扱い |
|---|---|
| U12 / U13 | 個人内変化と測定習慣の確立を重視 |
| U14 | 初期育成ベンチマーク |
| U16 | 外部比較が増える起点 |
| U18 | elite youth / academy 比較 |
| U20 | 上位育成・代表候補 |
| 18+ | 成人トップ・長期到達目標 |

## 9. 前提条件として保持すべき情報

基準値や測定値には、以下のメタ情報を持たせる。

- 年代
- 性別
- ポジション
- 競技レベル
- 国・地域
- 測定方法
- サーフェス
- 使用機材
- 単位
- 統計量
- サンプル数
- 出典
- 信頼度
- 採用区分

## 10. 今後の課題

- 世界標準レビューの整理
- 国別アカデミーデータの整理
- benchmark_sources の設計
- benchmark_candidate_values の設計
- 現行 benchmark_values.csv との関係整理
- Elastic 軸の根拠整理
- Body Composition の扱い整理
- RSA と Endurance の関係整理
