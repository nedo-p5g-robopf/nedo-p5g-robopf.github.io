---
layout: default
title: project2
permalink: /subpages/robocip/project2/
---

# 把持設計支援ツール
(2026年12月時点版) <br>
<br>
把持設計(ハンド設計)において、ロボット動作に対しての把持判定をシミュレーション上で提示 <br>
- 2指ハンド・小型剛体に対するロード・アンロード動作向け <br>
- 判定指標として、把持位置や動作における加速度に対する余裕度を評価 <br>
<img src="/subpages/robocip/把持設計支援1.png" alt="概略フロー" width="400">
<br>

### 把持位置の設定・動作設計
- 対象物のモデル登録と想定把持位置を設定し、シミュレータにてロード・アンロード動作を作成 <br>
- 使用するハンドモデルを登録（2指ハンド、グリッパ部分の構造やパッド仕様） <br>
<img src="/subpages/robocip/把持設計支援2.png" alt="モデル図" width="500">

### シミュレータ検証での判定提示
- 判定指標に基づく把持性の検証機能をシミュレータへのプラグインとして提供 <br>
- 動作/加速度や姿勢変化に対する把持部分への影響を推定 <br>
<img src="/subpages/robocip/把持設計支援3.png" alt="プラグインイメージ" width="400">
<br>
<br>
[← 元のページに戻る]({{ 'research/work-safety-design/' | relative_url }})
<br>