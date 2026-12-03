# ESP32 IMU TinyML Kit

![ESP32 IMU TinyML 套件封面：从 6 轴 IMU 数据到 ESP32 板上 INT8 推理](./cover.png)

**从 6 轴 IMU 数据到 ESP32 板上的 INT8 推理，一条可复现的 TinyML 动作识别完整流程。**

> **English.** A complete, reproducible pipeline from 6-axis IMU data to INT8 inference on an ESP32: synthetic-data generation → 1D-CNN training → full-integer quantization → C export → TensorFlow Lite Micro firmware (SELFTEST / INFER / COLLECT), plus a ~25-page bilingual guide. The included model is trained on **synthetic data**, the firmware has **not been tested on a physical board**, and this is **not a medical product**. This repository is a public overview; the full kit is sold on [Afdian](https://afdian.com/a/esp32imutinyml).

本仓库是套件的公开介绍页，不含付费源码与指南正文。完整压缩包（源码、固件、中英文 PDF 指南与参考运行结果）请见文末「[获取完整套件](#获取完整套件)」。

## 功能特点

把「6 轴 IMU（加速度计 + 陀螺仪）动作识别」从头到尾打通，每一步都有可运行的代码和验证：

- **数据**：合成数据生成器（5 类动作）+ 串口数据采集脚本 + 数据质检脚本
- **训练**：仅 7,653 个参数的 1D-CNN；滑窗 1 秒、50% 重叠；含数据增强；按「人」划分训练/测试，避免窗口重叠带来的泄漏
- **量化**：全整数 INT8（输入输出也是 int8），模型约 19 KB
- **导出**：自动生成 C 数组和板上自测数据
- **三重验证**：电脑上用真实 TFLite Micro 内核核对结果；设备端 C 预处理与 Python 逐位对照测试；固件 SELFTEST 自测
- **固件**：ESP-IDF 工程，支持 ESP32 / ESP32-S3；三种模式——SELFTEST（无需传感器）、INFER（接 MPU6050 实时识别）、COLLECT（录自己的数据）；最近 5 个窗口多数表决平滑输出
- **指南**：约 25 页，中文 + English 两个 PDF（窗口泄漏与按人划分、INT8 量化与验证、模拟器里踩到的 ESP-NN 坑、接线与排错、换成自己的数据重新训练）

## 套件里有什么

购买后可下载 `esp32-imu-tinyml-kit-v1.0.zip`（约 1.8 MB），内含：

| 目录 | 内容 |
|---|---|
| `guide/` | 指南 PDF（中文 + English，各约 25 页） |
| `python/` | 数据生成、训练、量化、导出、验证、质检与串口采集脚本 |
| `firmware/` | ESP-IDF 工程；与硬件无关的 C 核心可在电脑上用 gcc 做单元测试 |
| `results/reference_run/` | 一次完整运行的全部输出（INT8 模型、指标、图、日志） |
| `results/qemu_logs/` | QEMU 模拟器运行日志（含失败案例） |
| `LICENSE.txt` | 授权说明 |

授权要点：个人学习研究、以及用在你自己的项目/产品（含商用）中均可；不得转售、再分发或公开上传本套件及其基本未经修改的副本。TensorFlow、ESP-IDF、esp-tflite-micro、ESP-NN 等第三方组件遵循各自许可证。

## 支持的硬件与环境

| 项目 | 说明 |
|---|---|
| 开发板 | ESP32 或 ESP32-S3 |
| 传感器 | MPU6050 模块（常见 GY-521）；仅跑 Python 流程或 SELFTEST 时可不接传感器 |
| 软件 | Python（测试用 3.13）、TensorFlow 2.22、ESP-IDF 5.2+（测试用 5.4.2）、esp-tflite-micro 1.4.4 |
| 系统 | Linux / macOS / Windows（Windows 建议 WSL） |

上板还需 4 根杜邦线和一条数据线。引脚可在 `idf.py menuconfig` 中修改。

## 快速一览

下面是套件流程和默认接线的公开预览，便于判断是否适合你的板子与项目。完整脚本、固件与逐步说明在付费套件中。

### 推理流水线

```mermaid
flowchart LR
  A["6 轴 IMU<br/>50 Hz × 6 通道"] --> B["滑窗<br/>1 秒 / 50% 重叠"]
  B --> C["按通道归一化<br/>+ INT8 量化"]
  C --> D["1D-CNN<br/>TFLite Micro"]
  D --> E["多数表决<br/>5 窗 / 至少 3 票"]
  E --> F["稳定动作类别"]
```

合成数据演示的 5 类动作为：`idle`（静止）、`walk`（行走）、`wave`（挥手）、`circle`（画圈）、`shake`（摇晃）。要用于你自己的场景，需要按指南录自己的数据重新训练。

### 示例接线（ESP32 DevKit + GY-521 / MPU6050）

| MPU6050 | ESP32 DevKit | 说明 |
|---|---|---|
| VCC | 3V3 | 先确认模块支持 3.3 V 供电 |
| GND | GND | |
| SDA | GPIO21 | 可在 menuconfig 修改；ESP32-S3 常用 GPIO8 |
| SCL | GPIO22 | 可在 menuconfig 修改；ESP32-S3 常用 GPIO9 |
| AD0 | GND 或悬空 | 接 GND / 悬空 → 地址 `0x68`；接 VCC → `0x69`（需改固件地址） |

建议在 SDA/SCL 与 3V3 之间各加 4.7 kΩ 外部上拉（线较长时尤其需要）；许多 GY-521 模块板上已带上拉，请查看你的模块。该接线与 MPU6050 驱动**尚未在实体板上验证**，上板后请先跑 SELFTEST，再用采集模式确认读数是否合理。

## 说明与免责

请先读完再决定是否购买：

- **预训练结果基于合成数据。** 合成数据上的准确率数字（参考运行约 99%）**不代表真实世界**。这不是「买了就能识别你的动作」的成品模型。要用于实际场景，需要用自己采集的数据重新训练。
- **没有在实体开发板上测试过。** 固件在 ESP-IDF 5.4.2 下编译通过，并在 QEMU 模拟器里（ESP32、ESP32-S3）跑通 SELFTEST（10/10）。MPU6050 驱动、INFER / COLLECT 实时模式、以及真机延迟/功耗均**未实测**。模拟器通过不代表真板没问题，模拟器失败也不自动等于真芯片失败。
- **不是医疗产品。** 不得用于诊断、监护、跌倒报警或任何医疗 / 人身安全相关用途，也不对此作功能或效果声明。
- 需要自备 ESP32 / ESP32-S3 开发板和 MPU6050 模块才能上板；不接传感器也可以跑 Python 全流程和 SELFTEST。
- 套件按「现状」提供，不含一对一答疑，也不含任何担保。

## 获取完整套件

完整源码、固件、中英文指南与参考运行结果，请在爱发电一次性购买后下载：

**[https://afdian.com/a/esp32imutinyml](https://afdian.com/a/esp32imutinyml)**

这是一次性数字商品，不是按月赞助。购买后请尽快下载并自行保存压缩包。
