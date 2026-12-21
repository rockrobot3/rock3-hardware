# hardware —— 硬件事实六域（ADR-0033）

本目录是物理世界的**纯数据**真值，按功能层组织、不按芯片建目录。固定六个域，每个域
只回答一个问题（`rock3-hardware/index.toml` 是唯一名册，没有索引条目的文件不生效）：

| 域 | 回答的问题 | 命名 |
|---|---|---|
| `soc/` | 这颗 SoC / 模组有哪些能力与约束 | `<platform>.toml`（platform 即 rr-registry 读取键） |
| `boards/` | 这块板有哪些板载件、连接器与电源树 | `<board>.toml` |
| `components/` | 这块板上装了哪些器件实例、如何选型与替代 | `<board>-<refdes>.toml` |
| `interconnects/` | 片间 / 板间链路如何连、地址与电平如何分配 | `<link-id>.toml` |
| `harnesses/` | 线束、连接器 pinout 与线序 | `<harness-id>.toml` |
| `machines/` | 一台整机由哪些 SoC / 板 / 器件 / 链路 / 线束组成 | `<machine>.toml` |

六域事实表均已落位，全部登录 `index.toml`（每域条目须给 `name` 与 `file`）：

- `soc/`：六颗平台的供电、引脚与外设约束（`esp32`、`esp32s3`、`raspberry-pi-4`、`rk3566`、
  `spacemit-k1`、`spacemit-k3`）。
- `boards/`：六块物理板的 SoC 引用、连接器位号与电源树（`rk3566-zero3`、`raspberry-pi-4b`、
  `esp32s3-mini`、`esp32-mini`、`spacemit-k1`、`spacemit-k3`）。
- `components/`：板上器件实例（当前 `rk3566-zero3-J5` = INA219@0x40）。
- `interconnects/`：板间链路（Pi↔ESP32 classic 的三线 UART、Pi↔ESP32-S3 的三线 UART）。
  每份以 `machine` 外键指向所属机型（`index.toml` 同名条目同键）；当前为硬件域声明性登记，
  尚未被 rrd 装载链消费。
- `harnesses/`：每机一份物理线束（九字段同机型档），是迁移后的线束事实源。

**未在册/评估中**（不新增 `soc` 表，待评估立项）：ESP32 系列扩展（C3/C6/S2 等）
与树莓派同族（Pi 5 等）当前均未在册；Pi 5 与 Pi 4B 同属树莓派 64-bit 族但 SoC/平台
不同，不能沿用 `raspberry-pi-4` 表冒称覆盖，评估通过后另立表/档。

**迁移窗口**：`machines/<machine>.toml` 仍保留同一组 `[[wire]]` 供 rrd 装载（ADR-0033 允许
的两套路径），机型档另以 `board` / `harness` 外键指向本域事实；装载侧引用化批次完成后，
机型档只留外键。装载期按装配单推导定位（`<root>/hardware/machines/<machine>.toml`），与
装配单同时校验，对不上即拒启动。字段语义与九项判据见 [`machines/default.toml`](machines/default.toml)
头注——那份是格式的唯一说明处。

## machines

`machines/` 扁平、不建机型子目录：每台机器一份 `<machine>.toml`，文件头两键
`kind`（`reference | product | rig | devkit`）与 `mode`（`host | rtos | bare`）。
接线 `[[wire]]` 记录就在该文件内，九字段语义不变（⑦ 判据仍由装载门读）。
当前共 **11 份**机型档：

| 文件 | kind | mode |
|---|---|---|
| `machines/default.toml` | `reference` | `host` |
| `machines/spacemit-k1.toml` | `reference` | `host` |
| `machines/spacemit-k3.toml` | `reference` | `host` |
| `machines/distro.toml` | `product` | `host` |
| `machines/pi4b-solo.toml` | `product` | `host` |
| `machines/esp32s3-mini.toml` | `product` | `rtos` |
| `machines/pi4b-host.toml` | `rig` | `host` |
| `machines/pi4b-board.toml` | `rig` | `rtos` |
| `machines/pi4b-host-esp32-classic.toml` | `rig` | `host` |
| `machines/pi4b-host-esp32s3.toml` | `rig` | `host` |
| `machines/esp32-mini.toml` | `devkit` | `rtos` |

### 轴档案（共享目录）

舵机行程档案独立分文件、放共享目录 `machines/axis/<machine>-<axis>.toml`（例如
`machines/axis/esp32-mini-pan.toml`）。它不是机型目录，不破坏 `machines/` 的扁平性；
行程与接线的变更原因不同，继续分文件。装载侧按文件名 `<machine>-` 前缀只取本机档案。

## 规则

- 新增机型 = 在 `machines/` 新建 `<machine>.toml`（含 `kind` / `mode`）并在
  `index.toml` 登记，**不改代码**；没有对应装配单的机型文件不生效。
- 格式均匀性：各事实表顶层带 `schema = 1`（`soc/` 用 `schema_version = 1`）；
  `machines/` 与 `harnesses/` 的 `schema` 为声明性键，rrd 接线解析器只消费 `[[wire]]`。
- 电源与地一律显式登记（`[[wire]]`）；不可控电源线组（USB 枚举设备、SPI 模块）
  不立假线，在档头说明。
- 舵机行程是独立真值（`machines/axis/<machine>-<axis>.toml`），门 ⑨-e 保证"旧行程键名
  全仓零命中"，代码侧常量由 `rr3-codegen` 从该真值生成，重跑 diff 必须为空（门 ⑨-d）。
- 引脚级真值以装配单 `[pins]` 为准；`machines/` 只描述**线与供电**，不重复引脚分配。
