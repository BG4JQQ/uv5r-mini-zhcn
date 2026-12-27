# UV-5R Mini 中文固件

适用于宝锋 UV-5R Mini（硬件 V1.7 / 原厂 NRF V0.27）的 Open-UV5R-Mini 中文自定义固件。

## 本版内容（v1.0-zh）

- 中文界面（`UI_LANGUAGE=8`）
- 九宫格拼音中文输入法
- 中文频道名
- 主屏配色：选中频道暖黄色，等待频道白色，发射红色，接收绿色
- PTT-A/B 引脚对调（`ENABLE_SWAP_PTT=1`）：按 B 发射 B 侧，按 A 发射 A 侧

## 文件信息

- 文件：`firmware.bin`（419,728 字节）
- SHA256：`c23fc617e2b6494f30c22d7677e120754cf7e26ce97780be5afec88305a4df43`

## 刷机

- 增量更新（免拆机、无需按键进入全量模式）：用 `radio_update.py system --port COMx --image firmware.bin`，手台出现 `PC INSTALL` 时按 MENU
- 全量线缆更新模式：开机时按住 `PTT-A + =`；因本版已对调 PTT-A/B，对这部手台对应物理 B 键 + `=`

> 请确认手台型号/硬件版本匹配后再刷写，刷机有风险，责任自负。
