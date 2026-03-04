# 《一台旧手机 + 一个 Agent = 你的自动化 DeFi 基地》
## —— 用 BotDrop 和 fx-sdk skill 把 DeFi 变成可编程金融系统

适用人群：想用最小成本跑通 Agent + DeFi 的新手  
预计耗时：约 1 小时（最小闭环）  
最终结果：完成安装、模型配置、钱包签名验证

你抽屉里那台旧 Android 手机，不一定是电子垃圾。  
它可以是你第一台 24 小时在线的 Agent 节点。

这篇文章只做一件事：  
**用 半小时跑通「安装 -> 配置 -> 钱包签名」最小闭环。**

读完你会拿到 3 个结果：
- 一台能稳定在线的 OpenClaw 节点
- 一个可交互的消息通道（Telegram / Discord / 飞书）
- 一个可签名（可扩展到交易）的 Agent 钱包能力

快速导航：
- 先看「30 分钟速通清单」拿全局
- 再按 Step 1 -> Step 3 实操
- 最后看「从 Demo 到生产」决定下一步

---

## 为什么这件事值得做？

一句话：**小白也能在低成本下，快速跑通可复现的 Agent + DeFi 闭环。**

我用了 BotDrop 一段时间，体验是：
- 升级稳定，不折腾
- 成本比很多替代方案更低
- 交互更友好，上手更快

再加上旧 Android 手机本来就普及，基本不用额外买设备。  

---

## 30 分钟速通清单（先做完，再优化）

如果你时间很少，直接按这个最小闭环执行：

1. 安装 BotDrop，打开通知和后台权限  
2. 安装 OpenClaw，接一个可用模型  
3. 连接一个消息通道（推荐 Telegram）  
4. 发送 `ping` 测试消息，确认收发正常  
5. 在 `foundry-viem-wallet` 完成 `sign` 测试  
6. 安装 fx-sdk-skill完成fx protocol的交易

通过标准（必须都满足）：
- Dashboard 在线
- 频道双向收发正常
- `address == recovered`

---

## Step 1：安装 BotDrop（让旧机“活”起来）

官方安装文档：`https://docs.botdrop.app/installation/`

目标：
- 让旧手机稳定在线，不因锁屏/后台策略掉线

已知要求（官方）：
- Android 7+
- 至少 2GB 可用空间（OpenClaw + Node.js 约 500MB）

设备建议（实测经验）：
- **优先使用原生 Android 系统**（通常更稳，后台策略更可控）
- 我个人实测可用机型：**Pixel 5a**、**Solana Seeker**

操作要点：
1. 去 `https://botdrop.app` 下载 APK（或 GitHub Releases）
2. 安装并启动
3. 打开两项权限：通知 + 后台运行
4. 去系统电池设置，允许后台使用（非常关键）

一步步走的截图: 
- 下载页
![01-website.png](https://raw.githubusercontent.com/huwangtao123/openclaw-agent-article-public/main/images/01-website.png)
- 电池后台设置
![06-battery-settings.png](https://raw.githubusercontent.com/huwangtao123/openclaw-agent-article-public/main/images/06-battery-settings.png)

完成标准：
- App 能顺利进入 Setup 流程，不会锁屏后秒掉线

---

## Step 2：4 步配置 OpenClaw（从“装上”到“可用”）

官方配置文档：`https://docs.botdrop.app/setup/`

目标：
- 让 Agent 具备可用模型能力 + 可交互消息通道

按顺序做：
1. **Choose Your Agent**：选 OpenClaw，点 `INSTALL`（约 3-5 分钟）
2. **Choose Your AI Model**：选择模型提供商 + 填 API Key
3. **Connect a Channel**：连 Telegram / Discord / 飞书
4. **Done**：进 Dashboard，看网关状态

### Step 2 的重点：怎么选你的模型？

小白先记住一个原则：**先选“稳定 + 低成本 + 足够快”，不要一上来追最强参数。**

推荐用这个 3 条规则：
- **先能用**：先选你已经有 Key、能立即调用的模型
- **先稳定**：优先响应稳定、报错少的提供商
- **先省钱**：先用日常对话成本低的模型，跑通后再升级

一个实用顺序（新手版）：
1. 先用一个便宜稳定模型跑通消息往返
2. 再换到你目标模型做效果对比
3. 最后按预算决定长期默认模型

可以直接用这个决策表：

| 场景 | 优先目标 | 建议模型策略 |
|---|---|---|
| 首次部署 | 稳定、不报错 | 选你最熟悉且有余额的供应商 |
| 日常值守 | 成本可控 | 低价模型做默认路由 |
| 复杂任务 | 质量优先 | 临时切高阶模型处理，完成后切回 |

我的实际配置（可参考）：
- 我是通过 **custom BASE URL** 接入 `kilo.ai` 的模型
- 日常默认：`minimax-m2.5 Free`
- 遇到高难度请求：切换到 `opus`
注：这是我的默认策略，不是唯一标准，你可以按预算和稳定性调整。

配置示例（我的自定义 BASE URL）：
![my-kilo-custom-base-url.png](https://raw.githubusercontent.com/huwangtao123/openclaw-agent-article-public/main/images/my-kilo-custom-base-url.png)

官方 setup 截图（按流程）：
- 选择模型
![03-choose-model.png](https://raw.githubusercontent.com/huwangtao123/openclaw-agent-article-public/main/images/03-choose-model.png)
- Dashboard 在线状态
![07-dashboard.png](https://raw.githubusercontent.com/huwangtao123/openclaw-agent-article-public/main/images/07-dashboard.png)

完成标准：
- Dashboard 绿色在线
- 频道能收到第一条测试消息

---

## Step 3：加上钱包能力（先签名，再交易）

仓库：`https://github.com/huwangtao123/foundry-viem-wallet`

目标：
- 在不暴露明文私钥的前提下，让 Agent 具备签名/发送能力

### 安全边界怎么判断？给你一个 4 级框架

| Level | 你在做什么 | 钱包类比（通俗） | 主要风险 |
|---|---|---|---|
| L1 基础版 | 本地加密 keystore，运行时解密签名 | 像给助记词上锁后放在本机 | 机器被入侵时仍可能被解密使用 |
| L2 推荐版（你现在） | 分段密钥：`PART_A + PART_B + SALT` | 像把助记词拆开存，不再单点暴露 | 如果三段最后还是聚到同一环境，风险仍在 |
| L3 进阶版 | 分段 + 隔离（同一环境不长期拿全三段） | 除了拆开，还加流程隔离，一人/一机拿不全 | 运维复杂度上升，流程执行不到位会退化到 L2 |
| L4 生产版 | KMS/HSM/MPC 外部签名 | 私钥放“保险柜服务”，本机只拿签名结果 | 成本和接入复杂度最高 |

一句话：**L2 比 L1 更安全，L3 比 L2 多了“隔离”，L4 是企业级。**
新手默认建议：先稳定落在 **L2（分段密钥）**，再按资金规模升级。

### Agent 如何使用（最小操作）

1. 你对 Agent 说：`根据 https://github.com/huwangtao123/foundry-viem-wallet/blob/codex/secure-wallet-template/AGENT_WALLET.md 生成一个新钱包`
2. 给 Agent 的钱包打一点点 ETH
3. 你对 Agent 说：`我的钱包当前 ETH 余额`

操作示例截图（你的实际界面）：
![step3-agent-usage-screenshot-v2.png](https://raw.githubusercontent.com/huwangtao123/openclaw-agent-article-public/main/images/step3-agent-usage-screenshot-v2.png)

### 充值 ETH + 验证到账

给生成的钱包充值 
到账示例截图（你的实际界面）：
![step3-fund-confirm-screenshot.png](https://raw.githubusercontent.com/huwangtao123/openclaw-agent-article-public/main/images/step3-fund-confirm-screenshot.png)


参考来源（README / runbook）：
- `https://github.com/huwangtao123/foundry-viem-wallet`
- 重点章节：`Three implementation options`、`Split-Secret Design`、`Security boundary`

---

## Step 4：安装并使用 fx-sdk-agent skill（先查仓位，再执行）

Skill 地址：`https://github.com/AladdinDAO/fx-sdk/blob/main/skills/fx-sdk-agent/SKILL.md`

### 4.1 给 Agent 安装 skill

直接对 Agent 说：

`安装并学习这个 skill：https://github.com/AladdinDAO/fx-sdk/blob/main/skills/fx-sdk-agent/SKILL.md。安装完成后告诉我已加载的能力，并给我 3 条可直接执行的示例指令。`

完成标准：
- Agent 明确回复 skill 已安装/已加载
- Agent 能列出可用动作（如查询仓位、加减仓、调杠杆）
- Agent 给出可执行示例指令

### 4.2 先做只读查询：查仓位（推荐第一步）

先让 Agent 只调用查询能力，不执行交易。  
你可以直接给 Agent 这样的任务：

- `查询我在 ETH market 的 long 仓位，返回 positionId、杠杆、健康度、可减仓空间`
- `查询我在 BTC market 的全部仓位并按风险从高到低排序`

建议输出字段：
- `positionId`
- `market` / `type`
- `size` / `collateral`
- `leverage`
- `liqPrice`（清算价格）

### 4.3 再做执行：让 Agent 先给交易计划，再手动确认

当仓位查询没问题后，再让 Agent 处理执行动作，例如：
- `increasePosition`（加仓）
- `reducePosition`（减仓/平仓）
- `adjustPositionLeverage`（调杠杆）
- `depositAndMint`
- `repayAndWithdraw`

执行示例截图：
- 使用 `fxmint` 抵押 `WETH` 来 mint `fxUSD`
![step4-fxmint-weth-to-fxusd.png](https://raw.githubusercontent.com/huwangtao123/openclaw-agent-article-public/main/images/step4-fxmint-weth-to-fxusd.png)
- 归还 `fxUSD` 拿回抵押品（`repayAndWithdraw`）
![step4-repay-fxusd-withdraw-collateral.png](https://raw.githubusercontent.com/huwangtao123/openclaw-agent-article-public/main/images/step4-repay-fxusd-withdraw-collateral.png)

执行时固定 3 条规则：
1. 先返回 route / tx plan，不直接发交易
2. 参数显式给全：`market / positionId / token / amount / slippage`
3. 按 SDK 返回的 `txs` 顺序逐笔发送，避免 nonce 混乱


---

## 安全底线（一定放在心里）

- 先用测试网和小额资金
- 不截图私钥、不外传 `.env`
- 旧手机仅做实验环境，不放主钱包长期密钥
- API Key 记得限额、轮换、可撤销

---

## 常见卡点与排查（2 分钟版）

- **安装后掉线**：优先检查系统电池策略是否允许后台常驻  
- **模型不可用**：确认 API Key 有额度、地区可用、模型名正确  
- **频道无响应**：先确认 Bot 权限，再检查 Webhook/连接状态  
- **签名失败**：先看 `.env` 是否完整，再检查 keystore 名称与路径

---

## 一页检查表（发布前自检）

- [ ] 旧机后台权限已完全放开
- [ ] 模型 Key 有额度且可用
- [ ] 通道机器人权限完整
- [ ] keystore 路径和名称已验证
- [ ] `sign` 结果可复现（至少 2 次）
- [ ] 小额测试通过后再考虑真实资金

---

## 可转发金句（适合截图或做海报）

- **真正稀缺的不是设备，而是把复杂流程拆成可执行步骤的能力。**
- **链上 Agent 的专业，不在“自动得多快”，而在“每一步都可解释、可确认、可回放”。**
- **教程的终点不是看懂，而是复现。**

---

## 结尾（互动型，适合 X 传播）

你现在卡在哪一步？  
安装、模型 Key、通道连接，还是钱包签名？

---

## Publish Metadata
- Platform: X / Medium / Substack
- Target publish date: 2026-03-08
- Status: draft
