# Engineering Decision Governor（工程决策治理器）

Engineering Decision Governor 让 AI 编程代理对“已证明、范围内、答案唯一”的技术缺陷自主执行，同时把未定义产品行为、残余风险、发布决策和高影响生产操作保留给项目所有者。

[English](README.md)

[![使用 skills.sh 安装](https://skills.sh/b/ghost011118/engineering-decision-governor)](https://skills.sh/ghost011118/engineering-decision-governor/engineering-decision-governor)

## 它解决什么问题

编程代理常见两种相反错误：把日常技术实现也丢给所有者选择，或者擅自替所有者决定产品语义和风险。这个技能提供明确的权限边界与可重复的发现分诊流程。

每个发现都必须先验证，再分类为：

- `AUTO-FIX`：已证明、范围内、答案唯一、影响可控且可验证；
- `OWNER-DECISION`：调查后仍存在多个合理业务结果；
- `RECORD-ONLY`：真实但与当前任务无关的历史债务；
- `RELEASE-RISK`：缺失证据或运行风险影响发布信心；
- `DISMISSED`：误报、重复、纯风格建议或无法证明。

## 核心行为

- 修复前先冻结当前任务边界。
- 无论审查模型多强，都把审查意见当成待验证假设。
- 检查真实实现路径，以及被违反的需求、合同或不变量。
- 对确定性的范围内缺陷直接修复，不询问例行技术选择。
- 混合问题先修确定性部分，只上报最小剩余业务歧义。
- 在最终候选版本上验证，不能依赖旧提交或代理信心。
- 对发布风险给出 GO/NO-GO 建议，但不替所有者接受风险。

## 与另外两个 Governor 的关系

- **Engineering Decision Governor**：管理工程执行权限。
- **Project Context Governor**：检查工程过程使用的事实是否仍然新鲜可信。
- **Project State Governor**：把验证后的结果和决策跨会话、分支长期保存。

## 安装

使用 Agent Skills CLI：

```bash
npx skills add Ghost011118/engineering-decision-governor
```

也可以把仓库复制到代理的技能目录，然后调用 `$engineering-decision-governor`。

## 快速示例

```text
使用 $engineering-decision-governor 验证这些审查发现，修复已证明的范围内缺陷，只把真正的所有者决定和发布风险交给我。
```

## 运行要求

该技能不绑定特定供应商。代理如果能够读取源码、追踪执行路径、运行测试、检查 Git 差异，并对非平凡修改进行独立复核，效果最好。

## 安全边界

该技能不会赋予产品所有者权限，也不会授权破坏性生产操作、数据库风险接受、业务语义创造、无关清理或在证据不足时发布。

## 参与贡献

参见 [CONTRIBUTING.md](CONTRIBUTING.md)。安全问题请按 [SECURITY.md](SECURITY.md) 提交。

## 许可证

Apache License 2.0，详见 [LICENSE](LICENSE)。
