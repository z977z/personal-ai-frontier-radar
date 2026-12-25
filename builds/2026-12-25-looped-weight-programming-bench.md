# AI Build of the Day

Date: 2026-12-25

中文名：循环权重编程实验台  
英文名：Looped Weight Programming Bench  
一句话：用 LLM 写权重，用循环 transformer 执行算法

## 为什么今天做？

论文已给出可复现代码与权重，且 written transformer 可作为测试优化与可解释性方法的已知解基准。

## 实际使用场景

- 算法执行基准测试
- 优化方法对照实验
- 可解释性研究
- 长程推理长度外推验证

## Demo

选择算法任务 → 让 LLM 生成单步权重写入方案 → 组装循环 transformer block → 按输入规模循环执行 → 与梯度下降基线对比成功率与泛化规模

## AI 在里面真正做什么？

LLM 负责将算法单步逻辑转化为权重写入；循环 transformer 负责重复执行该确定性步骤。

## 技术方案

PyTorch、LoopedWSP 代码与权重、Maze-Hard 等基准、区间算术验证脚本

## MVP / 今日目标

今天只完成：复现 Maze-Hard 上 20K 权重 written transformer 的 100% 解决率，并对比同架构梯度下降基线。

- 难度：高
- 预计时间：2-4 周
- 预计代码量：中等（以论文仓库为基础，需适配任务与评测脚本）

## V2

扩展到更多算法基准，加入自动权重写入校验与失败模式分析，并支持自定义循环步数调度。
