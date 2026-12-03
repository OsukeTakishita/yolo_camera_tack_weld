# サードパーティ ソフトウェアとライセンス

このリポジトリには、以下の第三者ソフトウェア／モデルが含まれ、または実行時に読み込まれます。各ライセンスの条件はそれぞれの提供元の定めに従います。

## 学習済みモデル（ONNX）

いずれも Ultralytics のフレームワークで学習・エクスポートされたモデルで、**GNU AGPL-3.0** の対象です（YOLOv8 / YOLO11 のモデルはファイル内のメタデータにも AGPL-3.0 と明記されています）。再配布・改変する場合は AGPL-3.0 の条件が適用されます。

- ライセンス全文: [licenses/AGPL-3.0.txt](licenses/AGPL-3.0.txt)
- 提供元: Ultralytics（https://ultralytics.com）

| ファイル | ベースモデル | クラス |
| --- | --- | --- |
| `tack3_app_v7/best.onnx` | YOLOv5 | weld_tack_ok / weld_tack_ng |
| `tack3_app_test_v1_yolov8/best.onnx` | YOLOv8 | ok / ng |
| `tack3_app_v7.1_yolov11/best.onnx` | YOLO11m | ok / worning / ng |

## ONNX Runtime Web

- 提供元: Microsoft / ONNX Runtime contributors（https://onnxruntime.ai）
- ライセンス: **MIT License**（[licenses/MIT.txt](licenses/MIT.txt)）
- 実行時に CDN（jsDelivr）から読み込まれます。このリポジトリには同梱していません。
