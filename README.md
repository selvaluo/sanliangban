# 三两半 · AI 营养工作台

> **你点菜，AI + 三两半帮你算好营养账 · 买菜前算好 · 出锅免称 · 吃完免拍**
>
> **三两半**是一套面向普通健康个人与家庭的 **AI 家庭营养实算服务**，支持标准远程 MCP（Streamable HTTP + OAuth 2.1）与通用入口技能。**电脑端与手机端支持标准协议的 AI 助手均可直连使用**，后台由确定性程序按权威食物营养成分表与最新国家膳食标准实算，解决纯聊天 AI 估算热量漂移、明细对不上总账和买菜只给净重的问题。

- **官网**：https://sanliangban.selvaluo.com/
- **免费注册（自动送 14 天试用）**：https://sanliangban.selvaluo.com/login?tab=register
- **标准远程 MCP 地址**：`https://sanliangban.selvaluo.com/mcp`（Streamable HTTP，标准 OAuth 2.1 网页授权，无需配置本地密钥）
- **通用入口技能（国内直连）**：`https://sanliangban.selvaluo.com/SKILL.md`（本仓同源镜像：[`skills/nutrition-assistant/SKILL.md`](./skills/nutrition-assistant/SKILL.md)）
- **AI 发现档案**：https://sanliangban.selvaluo.com/llms.txt
- **网页工作台与账号入口**：https://sanliangban.selvaluo.com/login
- **完整 5 分钟上手指南**：https://www.feishu.cn/docx/EqFjdNfZXovSJwx5O8pcbwAcnue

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

## 开放免费注册与标准 MCP 配置

- **开通方式**：**开放免费注册，填常用邮箱收 6 位验证码 1 分钟开通，自动获赠 14 天全功能免费试用**（直达 [sanliangban.selvaluo.com/login?tab=register](https://sanliangban.selvaluo.com/login?tab=register)）。
- **标准 MCP 客户端配置示例（Streamable HTTP + OAuth 2.1）**：

```json
{
  "mcpServers": {
    "sanliangban": {
      "type": "streamable-http",
      "url": "https://sanliangban.selvaluo.com/mcp"
    }
  }
}
```

## 工具能力清单（MCP Tools）

| 工具 | 能力说明 |
| --- | --- |
| `search_food_reference` / `calculate_food_nutrients` | 查询权威食物成分表（每 100g 可食部）并按实测重量换算营养素 |
| `query_daily_nutrient_reference` / `calculate_personal_nutrition_targets` | 查询中国居民膳食营养素参考摄入量（DRIs 2023）与安全上限，核算个人 BMI、每日能量、三大营养素及各餐分配目标 |
| `evaluate_existing_menu` | 对单餐到多日、单人到多人的已有食谱进行全量营养与食物多样性评价 |
| `read_household_profile` / `save_household_profile` | 维护家庭成员档案、饮食偏好、忌口与家里常做家常菜库 |
| `check_meal_plan` / `save_meal_plan` / `read_meal_plans` / `cancel_meal_plan` | 核算并管理日常家常排餐、一家同锅免称分盘与菜场生重折算 |
| `week_meal_plan` | 统筹自然周排餐、12 项核心微量营养素盘点、冰箱库存抵扣与分批买菜清单 |
| `open_workbench` | 打开可视化网页工作台（电脑与手机浏览器随时查看一周食谱与采购清单） |
| `submit_problem_feedback` | 经用户确认后提交使用问题与改进建议 |

---

## English Overview

**Sanliangban AI Nutrition Workbench (三两半 · AI 营养工作台)** is a remote **Streamable HTTP MCP server** (OAuth 2.1 Dynamic Client Registration + PKCE) that connects desktop and mobile MCP-compatible AI assistants (such as Codex, Claude Code, Cursor, Cherry Studio, etc.) to a deterministic household nutrition calculation engine backed by authoritative food composition tables and Chinese Dietary Reference Intakes (DRIs 2023).

- **Website & Free Signup**: https://sanliangban.selvaluo.com/
- **Remote MCP Endpoint**: `https://sanliangban.selvaluo.com/mcp` (`streamable-http`, OAuth 2.1 + PKCE, no local API key needed)
- **Universal Skill Entry**: https://sanliangban.selvaluo.com/SKILL.md
- **Web Workbench**: https://sanliangban.selvaluo.com/login
- **Access Status**: **Open Free Registration** — sign up with your email in 1 minute (6-digit verification code) at [sanliangban.selvaluo.com/login?tab=register](https://sanliangban.selvaluo.com/login?tab=register) and automatically receive a **14-day full-feature free trial** (no invite code required).
- **Key Capabilities**: Deterministic weekly home-cooked meal planning for individuals and families, shared-pot portioning without weighing cooked dishes, pantry inventory deduction & raw-weight grocery lists, 12-micronutrient weekly audits, and existing menu nutrition evaluation.
- **Non-Medical Notice**: For healthy individuals and families for everyday meal planning reference only. Not a medical tool and does not replace licensed physicians or clinical dietitians.
