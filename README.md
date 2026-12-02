# 嵌入式系统实验仓库

| 项目 | 内容 |
| --- | --- |
| 姓名 | 郭大江 |
| 班级 | 24 电信一班 |
| 学号 | 2411020007 |
| 课程 | 嵌入式系统 |
| 实验平台 | STM32F407ZETx |
| 开发工具 | STM32CubeMX + Keil MDK-ARM / STM32CubeIDE |

## 一、仓库说明

本仓库是「嵌入式系统」课程的实验代码仓库。按课程要求，**所有实验统一放在这一个仓库内**，每个实验一个子文件夹，后续实验依次增加，不再新建多个仓库。

实验一、二、三由 STM32CubeMX 生成（`.ioc` 为工程配置文件），使用 Keil MDK-ARM 打开 `MDK-ARM/<工程名>.uvprojx` 编译、下载。实验四包含 STM32 工程和 Python 上位机，工程可用 STM32CubeIDE 或 Keil 打开，上位机运行 `上位机/server.py`。

## 二、目录结构

```text
xcc-embed-202401-2411020007/
├── README.md                    # 仓库说明：姓名、班级、学号、实验总说明
├── .gitignore                   # 过滤 CubeMX 临时文件与编译中间产物
├── 0501_LedWater/               # 实验一：LED 流水灯
│   ├── 效果图/
│   └── 实验报告/实验一.pdf
├── 0602_MatrixKey/              # 实验二：矩阵按键扫描与键值显示
│   ├── 效果图/
│   └── 实验报告/实验二.pdf
├── 08-10_02_PWM_BreathingLED/   # 实验三：PWM 调光与按键控制呼吸灯
│   ├── 实验三.ioc
│   ├── Core/ Drivers/ Startup/
│   ├── MDK-ARM/Lab3.uvprojx
│   ├── 效果图/
│   └── 实验报告/实验三.pdf
├── 1103_UART_Mobile_Web/         # 实验四：串口上报与手机网页监测
│   ├── ClockMonitor.ioc
│   ├── Core/ Drivers/
│   ├── Tests/ Tools/ Evidence/
│   ├── 上位机/server.py
│   ├── 效果图/
│   └── 实验报告/实验四.pdf
└── 实验报告/                      # 四份实验报告合并版 Word
```

前三个实验的文件夹内部结构一致：

```text
<实验文件夹>/
├── <工程名>.ioc        # STM32CubeMX 工程配置
├── Core/               # 用户代码：main.c、gpio.c 及启动文件
├── Drivers/            # HAL 库与 CMSIS
└── MDK-ARM/            # Keil 工程：.uvprojx / .uvoptx
```

## 三、实验列表

### 实验一：LED 流水灯（`0501_LedWater`）

- **功能**：8 个 LED 接在 PF0~PF7，程序每隔 200 ms 依次点亮其中一盏，形成流水灯效果，循环往复。
- **关键代码**：`Core/Src/main.c` 的 `while (1)` 循环中用 `HAL_GPIO_WritePin()` 移位点亮 `GPIO_PIN_0 << i`。
- **实验现象**：8 个 LED 依次点亮并熄灭，循环流动，完整周期约 1.6 s。

### 实验二：矩阵按键（`0602_MatrixKey`）

- **功能**：4×3 矩阵键盘，行线 PE0~PE3、列线 PE4~PE6，采用逐行扫描法并加 10 ms 软件消抖，识别键值 `0~9`、`*`、`#`。
- **关键代码**：`Core/Src/main.c` 中的 `MatrixKey_Scan()`（扫描与消抖）与 `LED_ShowValue()`（用 8 位 LED 以二进制显示键值）。
- **实验现象**：按下不同按键，LED 以二进制形式显示对应键值。

### 实验三：PWM 调光与按键控制呼吸灯（`08-10_02_PWM_BreathingLED`）

- **功能**：TIM10_CH1 在 PF6 上输出 10 kHz PWM，驱动低电平点亮的 LED L7；K1（PE0）外部中断记录按键事件，TIM6 提供 1 ms 节拍，主循环完成 20 ms 消抖和常亮、闪烁、呼吸三种模式切换。
- **关键代码**：`Core/Src/app.c` 中的 `HAL_GPIO_EXTI_Callback()`、`key_pressed()`、`App_Run()`；`Core/Src/tim.c` 中的 TIM6 配置。
- **工程入口**：`08-10_02_PWM_BreathingLED/实验三.ioc`；Keil 打开 `08-10_02_PWM_BreathingLED/MDK-ARM/Lab3.uvprojx`。
- **实验现象**：上电默认常亮，短按 K1 切换闪烁/呼吸；呼吸完整周期约 2 s，可将步长改为 2 得到约 4 s 版本。
- **说明**：`build.py` 可重新构建 base/arr/fast 三个版本；`实验记录.md` 记录参数计算和验收项。

### 实验四：串口上报与手机网页监测（`1103_UART_Mobile_Web`）

- **功能**：DHT11 采集温湿度并在 LCD 本地显示；USART1 经板载 USB 串口桥把 `ENV/ERR/ACK/TIME` 文本消息上传到电脑；电脑缓存最新样本并提供 HTTP 服务，手机浏览器访问电脑 IP:8765 查看实时数据、趋势和校时入口。
- **关键代码**：`Core/Src/monitor.c`（采集调度、串口队列、LCD 刷新、按键调时）、`Core/Src/telemetry.c`（文本协议）、`Core/Src/clock_protocol.c`（7 字节日期包与校验）。
- **上位机**：`上位机/server.py` + `上位机/station/`；`上位机/README.md` 给出运行方法和接口说明。
- **运行上位机**：
  ```powershell
  py -m pip install pyserial
  py 上位机/server.py --list
  py 上位机/server.py --port COMx
  ```
  然后电脑访问 `http://127.0.0.1:8765/`，手机访问 `http://<电脑局域网IP>:8765/`。
- **实验现象**：LCD 与网页同时显示真实温湿度；网页每秒刷新，历史最多 180 条，超过 7 s 无有效样本标记过期；校时以板端 `TIME,OK` 为成功依据。

## 四、实验报告与效果图

- 每个实验文件夹下均有：
  - `效果图/`：实验现场照片，保留原始文件名；
  - `实验报告/`：该实验单独的实验报告 PDF（含封面、正文和效果图）。
- 仓库根目录 `实验报告/` 保存四份报告合并版 Word：`2411020007-郭大江-嵌入式系统实验报告.docx`。

## 五、编译与烧录

1. （可选）用 STM32CubeMX 打开对应 `.ioc` 查看或修改外设配置。
2. 实验一至三用 Keil MDK-ARM 打开 `MDK-ARM/<工程名>.uvprojx`；实验四可用 STM32CubeIDE 导入 `1103_UART_Mobile_Web`，或按工程内 `build.py` 构建。
3. `Build`（F7）编译工程，`Download`（F8）烧录到开发板。
4. 编译产物（`Objects/`、`Listings/`、`*.axf`、`*.hex`、`*.map` 等）已被 `.gitignore` 过滤，不会提交到仓库，克隆后需在本地重新编译。

## 六、备注

实验报告和现象截图已补充到各实验文件夹；后续如有修改，直接替换对应文件即可。
