# Hi, I'm Lan Hequn

广东工业大学电子信息工程方向在读。我的长期主线是：

```text
嵌入式 -> 计算机视觉 -> 边缘 AI -> 软硬结合智能系统
```

我现在更关注把一个任务从输入、处理、模型/控制逻辑、硬件或部署结果、验证方式这条线真正跑通，并且能讲清楚为什么这样做。

## Current Focus

- **嵌入式与硬件**：C51、STM32、Keil、CubeMX、Proteus、嘉立创 EDA、PCB/原理图、平衡车控制链路。
- **视觉与边缘 AI**：YOLO、模型训练、ONNX/OM 转换、事件相机、SEE-Net、极端光照增强。
- **工程自动化**：RAG 助手、脚本化报告/PPT/论文生成、项目文档和 GitHub/Notion 归档。
- **数模与数据建模**：LightGBM、XGBoost、SHAP、TOPSIS、论文交付流程。

## Recent Summary

最近的学习和项目总览按 Notion 页面结构整理到：

- [Notion 阅读路径记录 2026-06-06](docs/notion-read-log-2026-06-06.md)
- [按 Notion 页面结构整理的近期学习与项目总结](docs/notion-page-structured-summary-2026-06-06.md)
- [Notion 页面与本地证据映射](docs/notion-evidence-map-2026-06-06.md)

这份总结按 Notion 页面划分，而不是按本地文件夹硬分项目。当前已覆盖：`pcb设计基础 -> 51单片机的原理版绘制`、`基于hi3519dv500的嵌入式开发 -> yolo训练/模型转换/个人理解/生成式数据增强`、`ai特训补习 -> rag 电信学术助手`、`数智代码框架 -> 软件 SPI/OLED/嵌入式分层`。

新拆分的 Notion 结构化项目仓库：

- [51 单片机核心板 JLC 工程](https://github.com/ianhequn/c51-core-board-jlc)
- [Hi3519DV500 YOLO 训练与 OM 转换](https://github.com/ianhequn/hi3519dv500-yolo-om-deploy)
- [电信学术 RAG 助手](https://github.com/ianhequn/telecom-rag-assistant)
- [数智代码框架：嵌入式分层与 SoftSPI/OLED](https://github.com/ianhequn/sz-embedded-code-framework)

## Featured Projects

### Embedded / Hardware

- [C51 DS1302 RTC Clock](https://github.com/ianhequn/c51-ds1302-rtc-clock)  
  DS1302 实时时钟通信 demo，练习 CE/SCLK/IO 三线时序、BCD 转换、寄存器读写和写保护控制。

- [C51 Passive Buzzer Demos](https://github.com/ianhequn/c51-passive-buzzer-demos)  
  无源蜂鸣器 demo，从软件延时翻转 IO 到定时器中断产生方波。

- [QG 51 Tower Defense](https://github.com/ianhequn/qg-51-tower-defense)  
  基于 Keil C51 的 51 单片机塔防项目骨架，练习定时器节拍、按键扫描、页面状态机、实体池和 LCD 显示调度。

- 51 单片机核心板 JLC 工程  
  2026-06-05 新建了一个面向新手理解的 51 最小系统核心板资料包，包含原理图、PCB、BOM、KiCad/JLC 导入包和网络说明。这个项目重点练习数据手册、封装焊盘、原理图网络、嘉立创 EDA 导入和 ERC/DRC 检查。

- STM32 平衡车与工作室代码  
  正在接触 STM32F103 平衡车工程、MPU6050/DMP、编码器、OLED、电池电压显示、PID 层、VOFA 和 Codeup 协作分支。

### Computer Vision / Edge AI

- [YOLO Paper Reproduction Notes](https://github.com/ianhequn/yolo-paper-reproduction-notes)  
  最小化 YOLOv1 机制 remake，重点理解 7x7 网格划分、目标责任分配、target encoding、IoU 和 NMS。

- 海思 YOLO 训练与 OM 转换链路  
  完成过 YOLOv5 训练、`.pt -> ONNX -> ATC -> .om` 转换、VOC2012 3 epochs 验证、CPPE-5 手套 A/B/C 数据增强实验，并整理了 PPT、模型文件、源码入口和 Notion 个人理解原文。

- SEE-Net 事件相机极端光照增强  
  已跑通本地最小闭环：小数据集下载、dataset loader 验证、event 可视化、官方 checkpoint CPU 推理和 prediction 输出。这个方向和事件相机、极端光照视觉、边缘增强前处理相关。

- [CLIP MLP vs Transformer Image Classification](https://github.com/ianhequn/clip-transformer-image-classification)  
  图像五分类对比实验，使用 CLIP 视觉特征 + MLP 分类头，并实现简化 ViT 风格 Transformer 分类器。

### AI Application / Automation

- [Data Cleaning Prediction Web](https://github.com/ianhequn/data-cleaning-prediction-web)  
  Flask 图片分类预测网站，包含图片上传、预测逻辑、Top-5 概率展示和基础前端页面。

- 电信学术 RAG 助手  
  一个最小可运行的通信/电信文献 RAG 项目：上传 PDF/DOCX/TXT/MD，切块，embedding，写入 ChromaDB，再用 DeepSeek 进行检索增强问答。

### Modeling / Research Workflow

- [Kaggle Titanic Competition](https://github.com/ianhequn/kaggle-titanic-competition)  
  Kaggle 入门项目，用来练习监督学习、特征工程、训练验证和提交流程。

- APMCM 洪水概率建模流程  
  完成过一次从解题、建模、图表、论文、PDF、支撑材料包到提交检查的完整流程，主要使用 LightGBM/XGBoost/RF、熵权-TOPSIS、SHAP 和灵敏度分析。

## How I Work

- 先把任务拆成输入、输出、核心流程和验证方式。
- 先跑通最小版本，再逐步补特征、模型结构或工程细节。
- 使用 AI 工具辅助理解和排错，但保留真实的实验边界和不足。
- 更重视可复用代码、工程文档、运行结果和可展示资产。

## Next

- 把 SEE-Net、海思 YOLO/OM、51 核心板、STM32 平衡车分别整理成独立可展示仓库。
- 等 Notion 可读后，按父页面和子页面结构补 `docs/notion-learning-summary.md`。
- 给 STR 数智代码补目录、README、截图或提交记录，让它从口头项目变成可展示资产。
