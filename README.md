[English](#english) | [中文](#中文)

![Digital Design](https://img.shields.io/badge/Digital_Design-111111?style=flat-square) ![License: MIT](https://img.shields.io/badge/License:_MIT-555555?style=flat-square)

---

## English

# IC-Design-Learning

From digital logic and on-chip buses to a custom INT8 NPU built with open-source EDA tools: I study each topic from a single primary textbook, practice on online problem sets, and complete the RTL, verification, and physical-design flows myself, with automated checks at every step.

## Learning Progress
<!-- progress:start -->
```
Current Campaign: I1 Digital Logic and Verilog · deadline 2027-02-21
  Reading  ░░░░░░░░░░░░░░░░░░░░   0%  0/6 items done · 0h logged / 13h planned
  Coding   ░░░░░░░░░░░░░░░░░░░░   0%  0/4 items done · 0h logged / 18h planned
  Hands-on ░░░░░░░░░░░░░░░░░░░░   0%  0/3 items done · 0h logged / 3.5h planned
Full Route: I1 → I5
  ░░░░░░░░░░░░░░░░░░░░   0%  0/5 campaigns done
Current Reading: I1-R01 Harris & Harris Chapter 1 (can start early)
Current Coding Task: I1-P01 First self-checking module mux2 (depends on I1-H01, H02; starts over winter break)
Current Hands-on Task: I1-H01 OSS CAD Suite + cocotb (can start early)
Last Studied: 2026-11-25
```
<!-- progress:end -->

## How I Study
| Goal | Workflow |
|---|---|
| Study theory (core track) + exercises (optional) | Read the current chapter of Harris & Harris on my own (no AI chat, ungraded); work through the matching exercises on HDLBits; tell Muse `"读完 <R id>"` (finished reading) or `"做完 <S id>"` (finished exercise) |
| Write `[me]` code (RTL, testbenches) | Tell GPT `"开始写代码"` (`"start coding"`) … `"结束"` (`"end"`), auto-archived at session end |
| Set up tools or run simulation / synthesis / backend | Tell Muse `"准备环境"` (`"prepare the environment"`) or `"做 <H task id>"` (`"do <H task id>"`) |
| View the full roadmap | [ROADMAP](start/ROADMAP.md): I1 digital logic → I2 buses and CDC → I3 NPU design → I4 UVM verification → I5 backend and FPGA demo |

## Study Log
[journey/](journey/README.md): milestone timeline, coding log, hands-on and reading logs, and notes.

## Results
<!-- results:start -->
| # | What I Built | Result | Repository |
|---|---|---|---|
| E1 | 1×4 systolic array row (AI-written Verilog from my spec) | 4 directed test cases passed; Yosys generic synthesis: 1859 cells, 227 flip-flops | [systolic-mac-1x4](https://github.com/lingquan11/systolic-mac-1x4) |
| E2 | 2×2 output-stationary array, full SKY130 backend flow (AI-executed) | GDS generated, 0 DRC violations, LVS clean; post-route setup slack −0.25 ns at 10 ns target (timing not closed) | [systolic2x2-asic-backend](https://github.com/lingquan11/systolic2x2-asic-backend) |
<!-- results:end -->

See [results/](results/README.md) for details (E1 and E2 are pre-campaign baselines that I will rebuild by hand in I3 and I5). Related repositories: [cpp-matmul-performance](https://github.com/lingquan11/cpp-matmul-performance) (CPU matrix multiplication) · [AI-Infra-Learning](https://github.com/lingquan11/AI-Infra-Learning) (CUDA track) · Workflow: [learning-workflow](https://github.com/lingquan11/learning-workflow) (shared rules, prompts, and progress checker)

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

详见 [results/](results/README.md)。相关仓库：[cpp-matmul-performance](https://github.com/lingquan11/cpp-matmul-performance)（CPU 矩阵乘法）· [ai-infra-plan](https://github.com/lingquan11/ai-infra-plan)（AI Infra 路线） · 工作流：[learning-workflow](https://github.com/lingquan11/learning-workflow)（本仓库和 cpp-matmul-performance 共用的规则、提示词和进度脚本）
