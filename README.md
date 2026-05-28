# Breast Cancer Diagnosis 乳腺癌预测与诊断模型复现

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)]()
[![Quarto](https://img.shields.io/badge/Rendered_with-Quarto-4051B5.svg)]()

## 项目简介

本项目为《数据科学与可重复性研究》课程作业。我们基于开源的 Python 数据科学栈，复现了 2022 年发表于 *IJERPH* 的高分文献中的乳腺癌机器学习预测模型。

项目通过分析威斯康星乳腺癌数据集 (WBCD) 中细胞核的 30 维形态学特征（如半径、纹理、平滑度等），构建并对比了逻辑回归 (LR)、支持向量机 (SVM)、朴素贝叶斯 (NB) 和随机森林 (RF) 四种分类器的诊断效能。

> **原文献:** Rasool, A., et al. (2022). Improved Machine Learning-Based Predictive Models for Breast Cancer Diagnosis. *Int. J. Environ. Res. Public Health*, 19(6), 3211.
> **原作者仓库:** [点击访问 GitHub](https://github.com/abdul-rasool/Improved-machine-learning-based-Predictive-Models-for-Breast-Cancer-Diagnosis)

## 数据来源

数据来自经典的 **Wisconsin Breast Cancer Dataset (WBCD)**。
为了保证项目 100% 的可重复性，本项目无需手动下载 CSV 文件，而是通过 `scikit-learn` 的 `datasets` 模块 API 自动实时拉取并构建数据集。

数据维度：
* 样本数：569 例 (357 例良性, 212 例恶性)
* 特征数：30 个连续型数值特征

## 目录结构

```text
├── data/                  # 数据说明文档
├── outputs/               # 存放渲染生成的图表与报告
├── .gitignore             # 忽略系统与缓存文件
├── requirements.txt       # 依赖包清单
├── report.qmd             # Quarto 数据分析与可重复性研究源码
├── report.html            # 最终生成的网页版研究报告
└── README.md              # 项目说明文档