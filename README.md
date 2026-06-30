# Codex Trade Customer Background Check Skill

一个用于外贸 B2B 客户背景调查的 Codex skill。它帮助销售团队从公司名、官网、邮箱、LinkedIn/B2B 平台页面、询盘内容、WhatsApp 记录、PDF 或截图中，生成有证据支撑的客户背调报告。

## What It Does

- 核验客户真实性：公司名称、官网、邮箱域名、地址、电话、社媒和第三方足迹是否一致。
- 判断商业价值：公司类型、可能采购角色、产品匹配度、采购可能性和开发角度。
- 识别风险信号：身份不一致、免费样品风险、付款异常、虚假采购、合规或声誉风险。
- 输出行动建议：优先级、下一步问题、推荐发送资料、沟通渠道和可直接发送的话术。

## Installation

Copy the skill folder into your Codex skills directory:

```bash
cp -R trade-customer-background-check ~/.codex/skills/
```

Then restart Codex so it can discover the new skill.

## Usage

Ask Codex something like:

```text
Use $trade-customer-background-check to investigate this customer:
Company: Example Trading LLC
Website: https://example.com
Email: buyer@example.com
Inquiry: ...
Our product: ...
```

也可以直接中文调用：

```text
用客户背景调查 skill 调查这个客户：公司名、官网、邮箱、询盘内容如下……
```

## Skill Contents

```text
trade-customer-background-check/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── report-template.md
    ├── risk-signals.md
    └── source-checklist.md
```

## Output

The skill produces a practical report with:

- 总体判断和优先级
- 关键信息表
- 真实性与可信度评分
- 产品匹配与采购可能性
- 风险信号
- 开发建议
- 可直接发送的话术
- 证据清单
- 未完成核验项

## Notes

This skill is designed for public, business-relevant research. It does not replace legal, sanctions, credit, or financial due diligence for high-stakes decisions.
