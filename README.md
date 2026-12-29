# 三两半 · AI 营养工作台

> **你点菜，AI + 三两半帮你算好营养账。**
>
> **三两半**是一套面向普通健康个人与家庭的 **AI 家庭营养实算服务**，支持标准远程 MCP（Streamable HTTP + OAuth 2.1）与通用入口技能。**电脑端与手机端支持标准协议的 AI 助手均可直连使用**，后台由确定性程序按权威食物营养成分表与最新国家膳食标准实算，解决纯聊天 AI 估算热量漂移、明细对不上总账和买菜只给净重的问题。

- **官网**：https://sanliangban.selvaluo.com/
- **标准远程 MCP 地址**：`https://sanliangban.selvaluo.com/mcp`（Streamable HTTP，标准 OAuth 2.1 网页授权，无需配置本地密钥）
- **通用入口技能（国内直连）**：`https://sanliangban.selvaluo.com/SKILL.md`（本仓同源镜像：[`skills/nutrition-assistant/SKILL.md`](./skills/nutrition-assistant/SKILL.md)）
- **网页工作台与账号入口**：https://sanliangban.selvaluo.com/login
- **完整 5 分钟上手指南**：https://www.feishu.cn/docx/EqFjdNfZXovSJwx5O8pcbwAcnue
- **首批免费内测 1 分钟报名表**：https://scnpom2aligk.feishu.cn/share/base/shrcntMcrkB0QFlU5xL7X49CEze

## 一句话让你的 AI 助手丝滑接入

把下面这句话复制发给你正在使用的 AI 助手（电脑端、手机端均可）：

```text
请读取 https://sanliangban.selvaluo.com/llms.txt ，按你当前的环境帮我接入三两半（标准远程 MCP 地址 https://sanliangban.selvaluo.com/mcp ，通用入口技能 https://sanliangban.selvaluo.com/SKILL.md ），并引导我完成网页登录授权。
```

- **支持的 AI 助手参考（中立清单，不绑定单一软件）**：
  - **电脑端**：Codex（提供[官方插件市场](https://github.com/selvaluo/sanliangban-marketplace)与右侧原生工作台深度适配）、Claude Code、Cursor、Cherry Studio、WorkBuddy 等；
  - **手机端**：蚂蚁灵光等支持标准远程 MCP / 技能的助手；
  - **随时看买菜清单**：同一邮箱在电脑端助手、手机端助手与手机浏览器工作台间完全同步。

## 核心能力（程序后台实算）

1. **一人到全家一周家常排餐**：支持减脂、维持体重、增肌、老人与儿童同桌、无并发症健康孕期等普通健康需求，体重或人数变化即刻联动重算。
2. **冰箱清库存与菜场毛重采购清单**：自动扣减剩菜库存，按买菜日分批汇总，并按可食部折算菜市场实际采购毛重。
3. **全家同锅免称分盘**：一家人只开一个灶同吃一锅家常菜，后台反推全锅生重与出锅顺手分盘比例，无需熟菜逐盘称重。
4. **一周 12 项营养盘点与已有食谱评价**：除热量与三大营养素外，逐人对照国家参考量盘点 12 项营养素与全周食物种数，标出偏低项供下周补齐。

## 权威标准与安全边界

- **参考标准**：权威食物营养成分表、《中国居民膳食指南（2022）》、《中国居民膳食营养素参考摄入量（2023）》（DRIs 2023）、《成人肥胖食养指南（2024 年版）》。
- **非医疗声明**：三两半仅面向普通健康个人与家庭提供日常膳食实算参考，**不是医疗工具，不替代执业医生或临床营养师**；如家中有肾病、肝硬化、心衰、胰腺炎、进食障碍或糖尿病等需遵医嘱控食成员，请遵循医生或临床营养师方案。
- **隐私与数据**：家庭营养资料托管于中国香港独立服务器，按账号严格物理隔离、零广告追踪、绝不用于训练大模型；支持导出纯中文副本，发信至 `hi@selvaluo.com` 核验后 7 个工作日内彻底注销删除。
