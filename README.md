[English](#english) | [中文](#中文)

![Digital Design](https://img.shields.io/badge/Digital_Design-111111?style=flat-square) ![License: MIT](https://img.shields.io/badge/License:_MIT-555555?style=flat-square)

---

## English

# IC-Design-Learning

A structured learning journey from digital circuits to my own NPU: from digital logic and on-chip buses to an NPU I design myself — read the main textbook for theory, do exercises in an online problem bank, and complete RTL, verification and backend work hands-on with open-source tools, every step machine-checked.

## Learning Progress
<!-- progress:start -->
```
Current Campaign I1 Digital Logic and Verilog · deadline 2027-02-21
  Reading ░░░░░░░░░░░░░░░░░░░░   0%  0/6 items done · used 0h / planned 13h
  Coding ░░░░░░░░░░░░░░░░░░░░   0%  0/4 items done · used 0h / planned 18h
  Hands-on ░░░░░░░░░░░░░░░░░░░░   0%  0/3 items done · used 0h / planned 3.5h
Full Route I1 → I5
  ░░░░░░░░░░░░░░░░░░░░   0%  0/5 campaigns done
Current Reading I1-R01 Harris & Harris Chapter 1 (can be read ahead)
Current Coding Task I1-P01 first self-check module mux2 (depends on I1-H01, H02; starts in winter break)
Current Hands-on Task I1-H01 OSS CAD Suite + cocotb (can be done ahead)
Last Studied 2026-11-25
```
<!-- progress:end -->

## How I Start Learning
| I want to | How |
|---|---|
| Learn theory (main line) + do exercises (side line, optional) | Read the current chapter of Harris & Harris (no AI conversation, no assessment); do the companion exercises on HDLBits; after reading / finishing, tell Muse "read <R id>" / "done <S id>" |
| Write code (RTL, testbench) | GPT: "start coding" … "end" (archived automatically at the end) |
| Set up the environment, run simulation / synthesis / backend | Muse: "prepare the environment" or "do <H task id>" |
| See the whole route | [ROADMAP](start/ROADMAP.md): I1 digital logic → I2 buses and clock-domain crossing → I3 NPU design → I4 UVM verification → I5 backend and demo |

## Learning Process
[journey/](journey/README.md): timeline, coding log, hands-on and reading logs, notes.

## Learning Outcomes
<!-- results:start -->
| # | What I did | Conclusion | Where |
|---|---|---|---|
| E1 | 1×4 systolic array row (Verilog, written by AI, spec by me) | 4 directed test cases passed; Yosys generic synthesis: 1859 cells, 227 flip-flops | [systolic-mac-1x4](https://github.com/lingquan11/systolic-mac-1x4) |
| E2 | 2×2 output-stationary array, full SKY130 backend flow (executed by AI) | GDS produced, DRC 0 violations, LVS matched; post-routing setup −0.25 ns (10 ns target) not converged | [systolic2x2-asic-backend](https://github.com/lingquan11/systolic2x2-asic-backend) |
<!-- results:end -->

See [results/](results/README.md) for details. Related repositories: [cpp-matmul-performance](https://github.com/lingquan11/cpp-matmul-performance) (CPU matrix multiplication) · [AI-Infra-Learning](https://github.com/lingquan11/AI-Infra-Learning) (CUDA route) · Workflow: [learning-workflow](https://github.com/lingquan11/learning-workflow) (the rules, prompts and progress scripts shared by the three repositories)

---

## 中文

# IC-Design-Learning

从数字电路一路学到我自己的 NPU：从数字逻辑、片上总线到自己设计的 NPU：读主教材学理论、在线题库做练习，用开源工具亲手完成 RTL、验证和后端，每一步都有机器验收。

## 学习进度
<!-- progress:start -->
```
当前战役 I1 数字逻辑与 Verilog · 截止 2027-02-21
  阅读 ░░░░░░░░░░░░░░░░░░░░   0%  0/6 项完成 · 已用 0h / 计划 13h
  编程 ░░░░░░░░░░░░░░░░░░░░   0%  0/4 项完成 · 已用 0h / 计划 18h
  动手 ░░░░░░░░░░░░░░░░░░░░   0%  0/3 项完成 · 已用 0h / 计划 3.5h
整条路线 I1 → I5
  ░░░░░░░░░░░░░░░░░░░░   0%  0/5 个战役完成
当前阅读 I1-R01 Harris & Harris 第 1 章（可以提前读）
当前编程任务 I1-P01 第一个自检模块 mux2（依赖 I1-H01、H02，寒假开始）
当前动手任务 I1-H01 OSS CAD Suite + cocotb（可以提前做）
最近学习 2026-11-25
```
<!-- progress:end -->

## 我怎么开始学习
| 我想 | 怎么做 |
|---|---|
| 学理论（主线）+ 做练习（支线，选做） | 读 Harris & Harris 的当前章节（不和 AI 对话，不考核）；配套练习在 HDLBits 上做；读完 / 做完对 Muse 说"读完 <R编号>" / "做完 <S编号>" |
| 写代码（RTL、testbench） | GPT："开始写代码" … "结束"（结束时自动归档） |
| 装环境、跑仿真 / 综合 / 后端 | Muse："准备环境" 或 "做 <H任务ID>" |
| 看整条路线 | [ROADMAP](start/ROADMAP.md)：I1 数字逻辑 → I2 总线与跨时钟域 → I3 NPU 设计 → I4 UVM 验证 → I5 后端与演示 |

## 学习过程
[journey/](journey/README.md)：时间线、编程日志、动手与阅读日志、笔记。

## 学习成果
<!-- results:start -->
| # | 做了什么 | 结论 | 在哪里 |
|---|---|---|---|
| E1 | 1×4 脉动阵列行（Verilog，AI 编写，我定规格） | 4 个定向用例通过；Yosys 通用综合 1859 个单元、227 个触发器 | [systolic-mac-1x4](https://github.com/lingquan11/systolic-mac-1x4) |
| E2 | 2×2 输出驻留阵列 SKY130 后端全流程（AI 执行） | 产出 GDS，DRC 0 违例、LVS 一致；布线后 setup −0.25 ns（10 ns 目标）未收敛 | [systolic2x2-asic-backend](https://github.com/lingquan11/systolic2x2-asic-backend) |
<!-- results:end -->

详见 [results/](results/README.md)。相关仓库：[cpp-matmul-performance](https://github.com/lingquan11/cpp-matmul-performance)（CPU 矩阵乘法）· [AI-Infra-Learning](https://github.com/lingquan11/AI-Infra-Learning)（CUDA 路线） · 工作流：[learning-workflow](https://github.com/lingquan11/learning-workflow)（三个仓库共用的规则、提示词和进度脚本）
