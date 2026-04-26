# Hi, I'm Lan Hequn

广东工业大学电子信息方向在读，正在把 AI 应用、机器学习基础和嵌入式 C 项目一步步做扎实。

我现在最关注的不是堆很多技术名词，而是把一个任务从输入、处理、模型或逻辑、结果验证这条线真正跑通，并且能讲清楚自己为什么这样做。

## Current Focus

- **AI 数据清洗与建模**：pandas、sklearn、Kaggle 入门流程、监督学习、模型评估
- **AI 模型训练与论文理解**：PyTorch、CLIP、Transformer、YOLO 核心机制 remake
- **嵌入式开发**：C51、Keil、Proteus、模块化 C 工程结构

## Featured Projects

### AI 模型训练

- [CLIP MLP vs Transformer Image Classification](https://github.com/ianhequn/clip-transformer-image-classification)  
  一个图像五分类对比实验。使用 CLIP 作为视觉特征提取器并接 MLP 分类头，同时实现简化 ViT 风格 Transformer 分类器。  
  我重点关注的是：预训练视觉特征为什么能更快达到高精度，以及从头训练 Transformer 时，patch embedding、CLS token、数据增强、AdamW、label smoothing、gradient clipping、learning rate schedule 和 early stopping 会怎样影响结果。

- [YOLO Paper Reproduction Notes](https://github.com/ianhequn/yolo-paper-reproduction-notes)  
  一个最小化 YOLOv1 机制 remake，不追求完整论文级训练，而是把目标检测里最关键的几步跑清楚：7x7 网格划分、目标责任分配、target encoding、IoU 计算和 NMS 后处理。  
  这个项目帮助我把“you only look once”从一句概念变成可以画出来、算出来、解释出来的流程。

### AI 数据清洗与应用

- [Data Cleaning Prediction Web](https://github.com/ianhequn/data-cleaning-prediction-web)  
  一个 Flask 图片分类预测网站，包含图片上传、预测逻辑、Top-5 概率展示和基础前端页面。  
  这个项目主要用于练习从模型推理到 Web 展示的完整链路。

### 嵌入式

- [QG 51 Tower Defense](https://github.com/ianhequn/qg-51-tower-defense)  
  一个基于 Keil C51 的 51 单片机塔防项目骨架。项目按 `config / timer / input / entity / game / display / main` 拆分模块，练习定时器节拍、按键扫描、页面状态机、敌人/子弹池和 LCD 显示调度。  
  我在这个项目里重点练习的是：在资源受限的单片机环境下，把游戏逻辑拆成清楚的 C 模块。

- [C51 DS1302 RTC Clock](https://github.com/ianhequn/c51-ds1302-rtc-clock)  
  一个 DS1302 实时时钟通信 demo，练习 CE/SCLK/IO 三线时序、BCD 转换、寄存器读写和写保护控制。  
  这个项目帮我把“外设通信”从调用函数变成更底层的位操作和时序理解。

- [C51 Passive Buzzer Demos](https://github.com/ianhequn/c51-passive-buzzer-demos)  
  一组无源蜂鸣器 demo，从软件延时翻转 IO 到定时器中断产生方波。  
  我重点理解了 `HalfPeriod` 控制音高、`TimeMs` 控制持续时间，以及 ULN2003 只是驱动电流、不负责产生频率。

- [STM32 Clock System Notes](https://github.com/ianhequn/stm32-clock-system-notes)  
  一个 STM32 时钟小系统的设计笔记，围绕 74HC595 级联显示、软件时间基准、按键/串口调时和程序分层展开。  
  这个仓库目前是规划和学习笔记，不是完整固件工程；我用它记录从 51 过渡到 STM32 时，如何把底层驱动、显示、时间管理和交互逻辑拆开。

## How I Work

- 先把任务拆成输入、输出、核心流程和验证方式。
- 先跑通最小版本，再逐步补特征、模型结构或工程细节。
- 使用 AI 工具辅助理解和排错，但会把关键代码和逻辑自己走明白。
- 不把学习项目包装成超出实际范围的系统，保留真实的实验边界和不足。

## Next

- 完成 Titanic / Kaggle 入门项目，系统练习监督学习流程。
- 继续整理 AI 数据清洗、模型训练和嵌入式三个方向的项目文档。
- 把每个项目的 README 补充成“背景、方法、结果、反思”的结构。
