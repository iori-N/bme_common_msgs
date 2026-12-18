# bme_common_msgs

## ロボットボートの共通メッセージ

[msg](msg) に定義を置き、[CMakeLists.txt](CMakeLists.txt) で生成対象を指定する。

| 用途 | 主な型 |
|---|---|
| 測位・航行 | GnssSolution、MavModes |
| 経路追従の記録 | AutoLog、ControlParams |
| 電力計測 | Ina228Measurement、PowerLoggerRaw、PowerLoggerSession |

達古武湖版の power_logger は上記の電力計測用3型を使う。型を変更したらワークスペースのルートで `colcon build --symlink-install` を実行し、`source install/setup.bash` 後に `ros2 interface show bme_common_msgs/msg/Ina228Measurement` などで確認する。過去の記録を読むときは収録時の型定義を使う。
