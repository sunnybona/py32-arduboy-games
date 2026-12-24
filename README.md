# py32-arduboy-games

一批 Arduboy 游戏（Arduino/AVR 平台）移植到 **PY32F003**（PY32Duino / `PY32Duino:PY32:GenF003` 板型）的工程集合，统一基于修改过的 Arduboy2 显示/按键/蜂鸣库，编译产物为可直接烧写的 `.bin` / `.hex`。

## 目录结构

| 目录 | 说明 |
| --- | --- |
| `arduboy_libs/` | 修改后的 Arduboy2 库（HAL / SPI / SSD1306 等多个变体），各游戏工程内也各带一份拷入版 |
| `Arduboy2/` | Arduboy2 库源码（参考用） |
| `ArduBreakout/` | ArduBreakout 打砖块 |
| `Astarok/` | Astarok 俯视角冒险射击 |
| `Bomberboy/` | Bomberboy 炸弹人 |
| `CastleBoy/` | CastleBoy 平台跳跃 |
| `Factor_9_5_02/` | Factor 9 射击 |
| `Kong/` | Kong（大金刚） |
| `MYBL_AB/` | MYBL 射击 |
| `Nineteen43/` | 1943 空战 |
| `OBN-Y01_Hollow_Seeker/` | OBN-Y01 Hollow Seeker |
| `OBN-Y02_Hopper/` | OBN-Y02 Hopper |
| `sansan/` | Sansan |
| `SHRUN_AB/` | SHRUN 跑酷 |
| `SRN_AB/` | SRN 纵版射击 |
| `UAPsMD2_13/` | UAPs MD2 |
| `VLQP_AB/` | VLQP |

每个游戏目录下：

- `*.ino` 及同目录的 `Arduboy2.*`（已适配 PY32 的库副本）——Arduino 工程源码
- `*.ino.d1_mini.bin` / `*.hex`——编译好的固件
- `build/`——Arduino 本地编译中间产物（不入库）

## 编译

1. Arduino IDE 安装 **PY32Duino** 开发板包（Arduino-PY32 内核）
2. 板型选择 `PY32Duino → PY32 GenF003`
3. 打开对应游戏的 `.ino` 直接编译烧写

## 说明

各游戏版权归原作者所有，此处仅保留移植所需的源码与适配改动，请遵循各游戏自带许可（如 `Nineteen43/LICENSE`）。
