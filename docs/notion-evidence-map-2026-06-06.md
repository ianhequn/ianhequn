# Notion 页面与本地证据映射 2026-06-06

> 这份文件把 Notion 页面结构和本地工程文件对应起来。
>
> Notion 负责“我怎么理解、我怎么学”；本地文件负责“代码、图片、模型、工程产物在哪里”。

## 1. pcb设计基础 -> 51单片机的原理版绘制

Notion 页面：

```text
pcb设计基础
-> 51单片机的原理版绘制
-> 元件和电路设计思路
-> 单片机最小应用系统
-> 画原理图（电源部分）
-> 画电路图（外围电路）
```

本地证据：

```text
C:\Users\ianhe\Desktop\STC89C52RC芯片使用手册.pdf
D:\cube\a\outputs\51_core_board_jlc\README.md
D:\cube\a\outputs\51_core_board_jlc\net_notes.md
D:\cube\a\outputs\51_core_board_jlc\51_core_board_jlc_import.zip
```

GitHub 展示建议：

```text
docs/notion-learning-summary.md
docs/schematic-notes.md
docs/jlc-import-notes.md
hardware/51_core_board_jlc_import.zip
```

## 2. 基于hi3519dv500的嵌入式开发

Notion 页面：

```text
基于hi3519dv500的嵌入式开发
-> yolo训练
-> 为什么要使用文件转换
-> 转换实例
-> 该任务的个人理解
-> 生成式网络对yolo的数据加强的作用
```

本地证据：

```text
D:\cube\a\notion_个人理解原文.md
D:\cube\a\README_海思项目任务2_汇报材料.md
D:\cube\a\README_YOLO代码部分.md
D:\cube\a\task2_report_final.pptx
C:\Users\ianhe\Desktop\海思项目任务2_汇报材料汇总
C:\Users\ianhe\Desktop\海思项目任务2_YOLO模型训练与转换汇报_兰贺群.pptx
C:\Users\ianhe\Desktop\hisi_yolo_stage2_artifacts
```

图片证据：

```text
C:\Users\ianhe\Desktop\海思项目任务2_汇报材料汇总\05_检测样例与预览图\VOC2012_3epochs_val_test\PR_curve.png
C:\Users\ianhe\Desktop\海思项目任务2_汇报材料汇总\05_检测样例与预览图\VOC2012_3epochs_val_test\F1_curve.png
C:\Users\ianhe\Desktop\海思项目任务2_汇报材料汇总\05_检测样例与预览图\VOC2012_3epochs_val_test\confusion_matrix.png
```

GitHub 展示建议：

```text
docs/notion-learning-summary.md
docs/model-conversion-notes.md
docs/training-results.md
docs/generative-data-augmentation.md
```

## 3. ai特训补习 -> rag 电信学术助手

Notion 页面：

```text
ai特训补习
-> rag 电信学术助手
-> 主业务逻辑代码
-> RAG 项目理解检测：10 题批改版
```

本地证据：

```text
D:\cube\a\telecom_rag_assistant
C:\Users\ianhe\Desktop\telecom_rag_assistant
```

代码结构证据：

```text
app/main.py
app/rag_core.py
data/uploads
data/vectorstore
```

GitHub 展示建议：

```text
README.md
docs/notion-learning-summary.md
docs/rag-flow.md
docs/code-structure.md
```

## 4. 数智代码框架

Notion 页面：

```text
数智代码框架
-> hal
-> base api
-> driver models
-> server models
-> RTE
-> 共享数据区
-> 算法模型
-> task models
-> 软件spi驱动oled
   -> 通用软件spi
      -> 代码结构详解
```

本地代码证据：

```text
D:\cube\a\SZ_lib_from_2026_01
D:\cube\a\SZ_lib_from_2026_01\SZ_Framwork
D:\cube\a\SZ_lib_from_2026_01\SZ_Framwork\docs\balancing_car_oled_pid_softspi_changes_2026_06_05.md
C:\Users\ianhe\Desktop\Codeup_latest_20260604\BalancingCarSTM32Test_001_mzybranch
C:\Users\ianhe\Desktop\Codeup_latest_20260604\SZ_lib_from_2026_01_CarFramework
```

Notion 中明确的分层理解：

```text
Tasks_Models：我要做什么
Algorithm Models：怎么算
Shared Data：数据放哪
RTE：我通过谁调用功能
Driver/Server Models：具体功能服务
BASE_API：统一硬件接口
PLATFORM：真实芯片和 HAL
```

代码结构证据：

```text
SZ_RTE/SZ_Driver_models/SZ_Driver_SoftSPI
SZ_RTE/SZ_Driver_models/SZ_Driver_OLED
SZ_Tasks_Models/SZ_OLED_Task
```

GitHub 展示建议：

```text
docs/notion-learning-summary.md
docs/architecture.md
docs/softspi-oled.md
docs/oled-pid-battery-notes.md
```

## 5. 图片放到 Notion 的原则

图片不能乱放到一个总页面，应该按 Notion 项目页挂载：

```text
51 板子图片
-> pcb设计基础 / 51单片机的原理版绘制

YOLO 指标图、检测图
-> 基于hi3519dv500的嵌入式开发 / yolo训练 或 转换实例

RAG 流程图
-> ai特训补习 / rag 电信学术助手

SoftSPI/OLED/平衡车调试图
-> 数智代码框架 / 软件spi驱动oled 或 相关任务页
```

本次没有继续上传新图片，因为用户要求先按 Notion 页面划分重做 GitHub 提交结构。后续上传图片前，应先确认目标 Notion 页面，避免证明材料脱离项目上下文。

