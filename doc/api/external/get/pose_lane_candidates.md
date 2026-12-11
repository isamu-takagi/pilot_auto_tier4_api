# /api/external/get/pose_lane_candidates

## Classification

- Behavior: Topic
- DataType: tier4_external_api_msgs/msg/PoseLaneCandidates

## Description

車両の現在位置において、現在レーンとして許容可能なレーン（lanelet）の候補を取得する。
[/api/routing/set_route](https://docs.autoware.org/main/design/autoware-architecture-v1/interfaces/ad-api/list/api/routing/set_route/) でルートを設定する際に、ルートの始点となるレーンを選ぶ目的で使用する。

## Requirement

- 自己位置を基準として、現在レーンとして許容可能なレーンの候補をすべて取得できること。
- 取得した候補の中から始点レーンを選んでルートを設定した場合、planning がそのレーンを現在レーンとして認識すること（[Constraints](#constraints) と [Route Constraints](#route-constraints) を満たす場合に限る）。
- rule-based の planner（behavior_path_planner）と AI ベースの planner（diffusion_planner / ml_planner）のどちらの構成でも、上記を満たすこと。

## Interface

```txt
builtin_interfaces/Time stamp
int64[] lanelet_ids
```

| Name        | Type                      | Description                                        |
| ----------- | ------------------------- | -------------------------------------------------- |
| stamp       | `builtin_interfaces/Time` | 判定に使った自己位置の時刻。                       |
| lanelet_ids | `int64[]`                 | 現在レーンとして許容可能な lanelet の ID。順不同。 |

## Behavior

一定周期で自己位置を基準に判定し、車両位置にある lanelet の種類に応じて、次のように候補を配信する。

- 車線（subtype が `road` の lanelet）: 下表の条件をすべて満たす lanelet を候補とする。
- 路肩（subtype が `road_shoulder` の lanelet）: 下表の条件をすべて満たす路肩について、その路肩と境界を共有する車線を候補とする。
  - 路肩はルートに含められないため、路肩自身は候補にしない。
  - 路肩と境界を共有する車線がない場合は、その路肩からは候補を出さない。
- 両方に該当する場合は、それぞれの候補をまとめて配信する。

| 条件                           | 初期値     |
| ------------------------------ | ---------- |
| 車両位置が lanelet 内にある    | 距離 0 m   |
| lanelet の向きと車両の向きの差 | 45° 以内   |
| lanelet の高さと車両の高さの差 | 1.5 m 以内 |

- lanelet の高さは、車両位置での lanelet の左右の境界の z を補間して求める。
- 閾値と配信周期はパラメータで設定する。
- 候補の順序に意味はなく、優先度などの付加情報も配信しない。

配信内容は次のとおり。

| 状況                                                         | 配信   | lanelet_ids |
| ------------------------------------------------------------ | ------ | ----------- |
| 候補あり                                                     | する   | 候補の ID   |
| 候補なし                                                     | する   | 空          |
| 自己位置の未初期化、地図の未受信など、計算に必要な情報がない | しない | -           |

## Constraints

- クライアントは、取得した候補の中から始点レーンを 1 つ選び、ルートの最初の segment の preferred_primitive に置くこと。
  - AI ベースの planner は各 segment の preferred_primitive しか参照しないため、alternatives に置くだけでは始点として認識されない。
  - 車両が路肩にいる場合も、始点レーンには候補（路肩と境界を共有する車線）を使う。路肩はルートに含められない（[Route Constraints](#route-constraints) を参照）。
- ルートは、[Route Constraints](#route-constraints) を満たすように作成すること。
  - 満たさない場合、候補から選んだ始点レーンを置いても、planning が始点レーン以外を現在レーンとして選ぶ可能性がある。
  - この API は、この制約が満たされているかどうかを検証しない。
- 自己位置推定の精度はこの API では考慮しない。自己位置推定が安定していることは、クライアントが確認すること。
- 候補は `stamp` の時点の自己位置で判定したものである。`stamp` が古い候補を使わないこと、および候補を受信してからルートを設定するまでの間に車両が動かないようにすることは、クライアントの責務とする。

## Route Constraints

> この章の制約は、この API ではなく `/api/routing/set_route` の制約である。後で `set_route` の資料に移動する。

- ルートには、始点レーン以外に、車両位置と重なる lanelet を含めないこと。
  - 重なりの判定は 2D で行い、lanelet の向きや高さは問わない。
  - pose_lane_candidates は高さで候補を絞るが、planning は高さを区別しない。そのため、候補に出ない高架上・高架下の lanelet もこの制約の対象になる。
- ルートの始点レーン以外の preferred lanelet が、車両位置の近くを通らないこと。
  - planner によっては、向きを見ずに、間引いた中心線の点との距離で始点を選ぶ。そのため、重なっていなくても近くを通る lanelet が始点として選ばれる場合がある。
- 上記を満たさない場合、planning が始点レーン以外を現在レーンとして選ぶ可能性がある。その結果、rule-based の構成では走行を開始できず、AI ベースの構成では誤ったレーンを前提に走行を開始する。
  - 周回ルート、交差点内からの発進、立体交差、対向車線を通るルートでは特に注意すること。
- ルートには、路肩（subtype が `road_shoulder` の lanelet）を含めないこと。
  - 路肩を含めてもルートの設定は成功するが、planning はルートに路肩が含まれることを想定していない。
- pose_lane_candidates は、上記の制約が満たされているかどうかを検証しない。
