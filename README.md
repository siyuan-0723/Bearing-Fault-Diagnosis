# 基于深度学习的轴承故障诊断 (Bearing Fault Diagnosis)

## 📌 项目简介
本项目基于凯斯西储大学 (CWRU) 真实工业轴承振动数据集，使用 Python 和 PyTorch 构建了一维卷积神经网络 (1D-CNN)。项目涵盖了从信号特征可视化、传统机器学习到深度学习端到端分类，并深入测试了模型在跨负载工况下的泛化能力。

## 🛠️ 技术栈
- **数据处理**：NumPy, SciPy (读取 .mat 信号), Scikit-learn
- **数据可视化**：Matplotlib, Seaborn (时域波形、频域 FFT、混淆矩阵)
- **深度学习**：PyTorch (1D-CNN, GPU 加速)
- **环境**：Anaconda, CUDA 11.8

## 🚀 核心功能与结果
1. **多分类故障诊断**：实现了正常 (Normal)、内圈 (Inner)、滚动体 (Ball) 和外圈 (Outer) 的四分类。
2. **从传统到深度学习**：对比了随机森林（83.33%）与 1D-CNN（100% 在同工况下）的表现。
3. **跨工况鲁棒性测试**：使用 0 HP (1797 rpm) 负载数据训练模型，直接在 1 HP (1772 rpm) 负载数据上进行测试，依然达到了 **100% 的准确率**，证明了模型强大的特征提取能力。
4. **显卡加速**：利用 RTX 2070 Super 进行 GPU 训练，10 个 Epoch 仅需 0.38 秒。

## 📂 文件结构
- `01_Data_visualization_and_RF.ipynb`: 信号读取、FFT 频域分析与随机森林分类
- `02_1D_CNN_Training_GPU.ipynb`: 1D-CNN 模型构建与同工况训练
- `03_Cross_Domain_Test.ipynb`: 跨工况 (0HP -> 1HP) 测试与混淆矩阵绘制
