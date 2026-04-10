# 欠驱动机器人学（中文LaTeX翻译）

[![GitHub](https://img.shields.io/badge/GitHub-Underactuated--Robotics--CN-blue?logo=github)](https://github.com/FrankJIE09/Underactuated-Robotics-CN)

本项目是 Russ Tedrake 的《Underactuated Robotics》的中文 LaTeX 翻译。

**在线阅读/下载**: [GitHub Releases](https://github.com/FrankJIE09/Underactuated-Robotics-CN/releases)

## 项目结构

```
underactuated_robotics_zh_latex/
├── main.tex               # 主文档，整合所有章节
├── main.pdf               # 完整编译后的PDF（276页）
├── metadata.json          # 元数据与章节信息
├── README.md              # 本文件
├── chapters/              # 各章节 LaTeX 文件（内容片段，供main.tex包含）
│   ├── 01-全驱动与欠驱动系统.tex
│   ├── 02-简单摆.tex
│   └── ...（共20章）
├── source/                # 源文本文件
│   ├── full.txt           # 完整PDF文本
│   ├── chap-01.txt       # 第1章原文
│   └── ...
└── figures/               # 图目录（待添加）
```

## 章节列表

| 章节 | 英文标题 | 中文标题 | 状态 | 校验 |
|------|----------|----------|------|------|
| 1 | Fully-actuated vs Underactuated Systems | 全驱动与欠驱动系统 | ✅ 已翻译 | ✅ 通过 |
| 2 | The Simple Pendulum | 简单摆 | ✅ 已翻译 | ✅ 通过 |
| 3 | Acrobots, Cart-Poles, and Quadrotors | 杂技机器人、小车-摆杆与四旋翼 | ✅ 已翻译 | ✅ 通过 |
| 4 | Simple Models of Walking and Running | 行走与奔跑的简单模型 | ✅ 已翻译 | ✅ 通过 |
| 5 | Highly-articulated Legged Robots | 高自由度腿式机器人 | ✅ 已翻译 | ✅ 通过 |
| 6 | Model Systems with Stochasticity | 随机性模型系统 | ✅ 已翻译 | ✅ 通过 |
| 7 | Dynamic Programming | 动态规划 | ✅ 已翻译 | ✅ 通过 |
| 8 | Linear Quadratic Regulators | 线性二次调节器 | ✅ 已翻译 | ✅ 通过 |
| 9 | Lyapunov Analysis | 李雅普诺夫分析 | ✅ 已翻译 | ✅ 通过 |
| 10 | Trajectory Optimization | 轨迹优化 | ✅ 已翻译 | ✅ 通过 |
| 11 | Policy Search | 策略搜索 | ✅ 已翻译 | ✅ 通过 |
| 12 | Motion Planning as Search | 作为搜索的运动规划 | ✅ 已翻译 | ✅ 通过 |
| 13 | Feedback Motion Planning | 反馈运动规划 | ✅ 已翻译 | ✅ 通过 |
| 14 | Robust and Stochastic Control | 鲁棒与随机控制 | ✅ 已翻译 | ✅ 通过 |
| 15 | Output Feedback | 输出反馈 | ✅ 已翻译 | ✅ 通过 |
| 16 | Algorithms for Limit Cycles | 极限环算法 | ✅ 已翻译 | ✅ 通过 |
| 17 | Planning and Control through Contact | 接触中的规划与控制 | ✅ 已翻译 | ✅ 通过 |
| 18 | System Identification | 系统辨识 | ✅ 已翻译 | ✅ 通过 |
| 19 | State Estimation | 状态估计 | ✅ 已翻译 | ✅ 通过 |
| 20 | Model-Free Policy Search | 无模型策略搜索 | ✅ 已翻译 | ✅ 通过 |

## 使用说明

### 编译完整文档

使用 `main.tex` 可编译包含所有章节的完整PDF：

```bash
cd underactuated_robotics_zh_latex
xelatex main.tex
```

已生成的 `main.pdf` 共 **276页**，包含所有20章内容。

### 编译单章

各章节文件现在为内容片段（供main.tex包含），如需单独编译，需要添加文档结构：

```latex
\documentclass[UTF8,a4paper]{ctexart}
\usepackage{amsmath,amssymb,amsthm}
\begin{document}
\input{chapters/XX-章节名.tex}
\end{document}
```

## 翻译质量

- **全部20章已完整翻译**，包含所有定义、示例、公式和练习
- 各章节已整合到主文档中，可通过 `main.tex` 统一编译
- 数学公式和术语保持一致性
- 通过体量校验（行数比 > 0.40，除源文件极短章节外）
- 总计8161行LaTeX代码，14625行源文本

## 编译说明

每个 `.tex` 文件都是独立可编译的文档。使用 XeLaTeX 编译：

```bash
cd chapters
xelatex -interaction=nonstopmode "01-全驱动与欠驱动系统.tex"
```

## 技术细节

- 使用 ctexart 文档类支持中文
- 包含 amsmath, amssymb, amsthm 等数学包
- 公式按原书编号格式保留
- 使用 UTF-8 编码
