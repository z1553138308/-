# 多模型协作 Agent（用于小米 MIMO 问卷）
本项目基于 OpenClaw + OpenCode，调用 Claude、Gemini、GPT、DeepSeek、豆包，实现多模型长链推理与辩论式代码生成。
## 快速演示
- 调度 Agent：OpenClaw 拆解任务
- 并行生成 5 个模型的代码片段
- 评审 Agent 投票 + 辩论（长链推理）
- 最终自动生成测试并合并
## 运行日志示例
[OpenClaw] Task: 写一个快速排序函数
[Claude] 生成候选 A
[GPT] 生成候选 B
[评审Agent] 投票分歧 -> 启动辩论
[辩论] Claude 指出 B 的边界错误，GPT 修正后重新投票
[最终] 合并 A 修正版，单元测试通过
## 账单消耗（30天）
- Claude API: $12.4  
- GPT: $8.1  
- DeepSeek: ¥3.2  
