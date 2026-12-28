# 在中国大陆开通 ChatGPT Plus / Pro 与 Claude Pro：没有海外卡怎么订阅（2026 年 12 月更新）

> **一句话**：在中国大陆开通 ChatGPT Plus、ChatGPT Pro 或 Claude Pro，官方结账只收国际卡，支付宝和微信不能直接付给 OpenAI 或 Anthropic。这份指南对比自己订阅和开通到本人账号的几种方式，讲清 Session / Claude Session Key 的安全边界、各套餐价格与到账时效，以及下单前该核对什么。
>
> **English summary**: A facts-first guide for people in mainland China who want ChatGPT Plus / Pro or Claude Pro / Max / Ultra on **their own accounts**. It compares paying the official checkout yourself with having a subscription activated on your existing account, explains the Session and Claude Session Key security boundary, and lists current prices and delivery timing for [XingqiaoSub (星桥订阅)](https://xingqiaosub.com/?utm_source=github&utm_medium=readme&utm_campaign=guide_repo). Not legal or financial advice.
>
> **利益相关 / Affiliation**：本仓库由星桥订阅（[xingqiaosub.com](https://xingqiaosub.com/?utm_source=github&utm_medium=readme&utm_campaign=guide_repo)）维护。文中会把星桥列为开通方式里的一个选项，请把这一点纳入判断，并自行交叉核实。
>
> **最后核实 / Last checked**：2026-12-28。价格、付款通道和平台政策会变，下单前请以 [星桥价格页](https://xingqiaosub.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=guide_repo) 和 OpenAI / Anthropic 官网为准。

## 目录

1. [为什么在中国大陆开通付费版会卡住](#1-为什么在中国大陆开通付费版会卡住)
2. [自己订阅和开通到本人账号：方式对比](#2-自己订阅和开通到本人账号方式对比)
3. [Session 与 Claude Session Key：安全边界](#3-session-与-claude-session-key安全边界)
4. [ChatGPT：Go / Plus / Pro 三档 / Credits](#4-chatgptgo--plus--pro-三档--credits)
5. [ChatGPT Pro 升级：Plus 怎么升到 Pro](#5-chatgpt-pro-升级plus-怎么升到-pro)
6. [Claude Pro 国内订阅：Pro / Max / Ultra](#6-claude-pro-国内订阅pro--max--ultra)
7. [Codex 额度不够：加购 Credits 还是升级](#7-codex-额度不够加购-credits-还是升级)
8. [怎么判断一家开通服务靠不靠谱](#8-怎么判断一家开通服务靠不靠谱)
9. [星桥订阅怎么下单](#9-星桥订阅怎么下单)
10. [价格表](#10-价格表)
11. [FAQ](#11-faq)
12. [更新记录](#12-更新记录)
13. [English](#english-short-version)

---

## 1. 为什么在中国大陆开通付费版会卡住

- OpenAI / Anthropic 官方结账只收国际卡，国内发行的银行卡经常被拒；
- 想继续用自己的账号和聊天记录，不想换成别人注册好的账号或多人共用的账号；
- 搜「ChatGPT 代充」「GPT 代充」「Claude 代充」时信息很杂：有的要密码，有的交付的不是你自己的账号，有的价格明显低于官方折算。

这份指南只整理**可以核对的事实和判断方法**，帮你选路，不替你做决定。

**风险边界先说清楚**：

- OpenAI / Anthropic 的服务条款对地区和支付方式有规定，第三方代付是否符合条款，以官方条款为准；
- 代充只解决付款这一步，**不能保证**账号之后不会被官方限制。账号被限制通常和支付、登录环境、使用方式等多个因素有关；
- 本文不构成法律、税务或投资建议。

## 2. 自己订阅和开通到本人账号：方式对比

| 方式 | 用的是谁的账号 | 需要交出什么 | 主要门槛 | 主要风险 |
|---|---|---|---|---|
| ① 官网自己付 | 自己的 | 无 | 能通过官方结账的国际卡 | 国内卡常被拒；账单地区与使用地区不一致 |
| ② App Store / Google Play 内购 | 自己的 | 无 | 可购买订阅的商店账号和付款方式 | 价格按商店地区定，通常高于官网折算 |
| ③ 虚拟卡自己绑卡 | 自己的 | 无 | 会自己开卡、绑卡、处理扣款失败 | 卡被拒付；开卡平台停服导致余额受损（如 WildCard 虚拟卡业务 2025-07-12 停服） |
| ④ 人民币开通到本人账号（代充） | 自己的 | 看平台：ChatGPT 通常是 Session，Claude 看平台 | 人民币或支付宝付款 | 平台是否守信、凭证怎么处理，各家差别大 |
| 别人注册好的账号 / 多人共用的账号（不建议） | 不是你的 | 对方给你登录信息 | 无 | 可能被收回、改密，聊天记录不归你，出问题难维权 |

**判断原则**：账号是你自己的、不用交密码、开通失败能退、价格说得清来源。如果你有能正常付款的国际卡，优先走 ①。

## 3. Session 与 Claude Session Key：安全边界

### ChatGPT Session

Session 是你在浏览器里的 ChatGPT 登录状态。用 Session 开通的流程一般是：

1. 用电脑或手机**浏览器**登录 ChatGPT（ChatGPT App 里拿不到）；
2. 打开 `https://chatgpt.com/api/auth/session`；
3. 完整复制页面内容，粘贴给平台，用于核对账号和完成本次开通。

它代替了密码，但仍然敏感：拿到它的人，在它失效前可以像你一样访问账号。

- Session 不包含你的密码，不会连累你在别的网站重复使用的密码；
- 开通确认成功后，在 ChatGPT「设置 → 安全 → 活跃会话」里选「退出所有会话」，交出去的 Session 随之失效（OpenAI 说明最长约 30 分钟生效），订阅和聊天记录不受影响；
- **开通完成前不要退出登录**，否则开通会中断。

### Claude Session Key

Claude Session Key 是授权平台登录你本人 Claude 账号、处理订阅订单的登录凭证。它**不是** API Key，也**不是**一次性验证码，提交后不会自动失效。

- 星桥的获取方式：在电脑端 Chrome 登录本人的 Claude 账号，按页面指引安装插件，点「Copy SK」，粘贴到充值信息页并确认授权，同时填写充值邮箱；
- 它可用于访问聊天等账号信息，所以只交给你核对过的平台，不要公开分享；
- 开通完成后，可以在 Claude 的账号设置里撤销相关登录会话。

详细说明见 [docs/session-safety.md](docs/session-safety.md) 和星桥的 [账号安全说明](https://xingqiaosub.com/support/security?utm_source=github&utm_medium=readme&utm_campaign=guide_repo)。

## 4. ChatGPT：Go / Plus / Pro 三档 / Credits

| 套餐 | 官方参考 | 星桥标价（人民币/月） | 适合谁 |
|---|---|---|---|
| ChatGPT Go | $8/月 | ¥99 起 | 偶尔聊天、查资料，额度比 Plus 少 |
| ChatGPT Plus | $20/月 | ¥165 起 | 大多数人的主力档：写作、做图、深度研究、Codex |
| ChatGPT Pro 标准用量（官方 Pro 100，原 5x） | $100/月 | ¥850 起 | 用量高于 Plus |
| ChatGPT Pro 高用量（官方 Pro 200，原 20x） | $200/月 | ¥1299 起 | 用量高于标准用量档 |
| ChatGPT Pro 最高用量（官方 Pro 500，原 50x） | $500/月 | ¥3299 起 | 三档中用量最高，含超快模式 |
| ChatGPT Credits 500 / 1000 点（加购） | 见官网 | ¥199 起 / ¥349 起 | 已在订阅 Plus 或 Pro，Codex 等额度用完后继续用 |

怎么选：日常够用选 Plus；只是偶尔用可以看 Go；经常撞 Plus 额度再看 Pro 标准用量，还不够再往上选。**Credits 不是订阅**，要求账号**正在订阅** Plus 或 Pro，购买后 12 个月内有效。

## 5. ChatGPT Pro 升级：Plus 怎么升到 Pro

- **谁能升级**：ChatGPT Plus 或更低的 Pro 档可以升到更高的 Pro 档，**不限原来在哪买的**。免费账号直接开通任意套餐，这叫开通，不叫升级。
- **正在用的 Go**：不能中途换成 Plus 或 Pro，到期后再开通。
- **怎么计价**：按目标套餐全价付款，原套餐剩余天数不退不抵，新套餐有效期从升级成功当天起算 30 天。
- **升级前**：原订阅要先关闭自动续费，检查确认已关闭后才能继续付款。
- **到账时效**：升级订单由人工核对开通，**不承诺固定到账时间**；付款成功后会有邮件发到充值邮箱，可以在订单页查看进度。

## 6. Claude Pro 国内订阅：Pro / Max / Ultra

Claude 有三套容易混的账：网页 / App 的 **Pro / Max / Ultra 订阅**、**API 按量计费**，以及跟着订阅走的 **Claude Code**。Claude Code 没有单独的购买入口，订 Pro、Max 或 Ultra 就包含 Claude Code；API 余额是另一回事。

| 套餐 | 官方参考 | 星桥标价（人民币/月） | 用量说明 |
|---|---|---|---|
| Claude Pro | $20/月 | ¥299 起 | 轻量编程与日常使用，含 Claude Code |
| Claude Max | $100/月 | ¥999 起 | 每 5 小时、每周都是 Pro 的 5 倍 |
| Claude Ultra（原 Max 20x） | $200/月 | ¥1699 起 | 每周用量是 Pro 的 10 倍 |

**Claude 新开通的账号条件**（以星桥页面为准）：

- 本人的免费账号；
- 已在 Claude 通过实名认证（KYC）；星桥不代办实名认证；
- 注册地区、验证手机号归属地和日常访问地区保持一致，目前推荐美国。

条件不符可能开通失败，付款前先确认。

**Claude 退款边界**：未开通且账号未被封禁的，核实后退款，仅扣除实际发生且无法退回的支付手续费，没有这类手续费则全额退回。开通过程中或开通后账号被限制或封禁，不予退款。

**到账时效**：Claude 全部订单由人工处理，**不承诺固定到账时间**。

## 7. Codex 额度不够：加购 Credits 还是升级

Codex 的额度跟着 ChatGPT Plus / Pro 订阅走。额度用完后有两条路：

1. **加购 ChatGPT Credits**（500 点 ¥199 起，1000 点 ¥349 起）：账号必须正在订阅 Plus 或 Pro，不看自动续费；
2. **升级到更高的 Pro 档**：见第 5 节，升级订单人工处理。

两种都是加到你自己的 ChatGPT 账号上。

## 8. 怎么判断一家开通服务靠不靠谱

用同一张表核对任何平台（包括星桥）：

| 要看的 | 可以放心的信号 | 需要警惕的信号 |
|---|---|---|
| 账号归属 | 开通到**你自己的账号** | 发给你别人的登录信息，或多人共用一个账号 |
| 凭证 | 不要密码；说得清 Session / Session Key 用来做什么、怎么保存 | 索要密码、支付密码，或长期代收短信验证码 |
| 价格 | 说得清构成（含通道成本，通常略高于官方折算） | 明显低于官方折算价 |
| 退款 | 「开通失败退款」的条件写在网站上 | 含糊，只在聊天里口头承诺 |
| 到账 | 区分自动处理和人工处理，不乱承诺时间 | 对所有订单都承诺几分钟到账 |
| 主体 | 有独立官网、订单号、能联系到的售后 | 只在二手平台或群里报价 |

官方定价以 [ChatGPT 价格页](https://chatgpt.com/pricing/) 和 [Claude](https://claude.ai/) 为准。星桥维护的对比文章（含利益相关）：[国内 ChatGPT Plus 代充平台怎么选](https://xingqiaosub.com/blog/chatgpt-plus-recharge-platform-comparison?utm_source=github&utm_medium=readme&utm_campaign=guide_repo)。

## 9. 星桥订阅怎么下单

官网：[xingqiaosub.com](https://xingqiaosub.com/?utm_source=github&utm_medium=readme&utm_campaign=guide_repo)。以下按官网公开页面整理（2026-12-28），以官网为准。

**三步下单（先提交凭证，校验通过后付款）**

1. **选套餐，提交登录凭证**：ChatGPT 各套餐（Go、Plus、Pro、Credits）粘贴 Session，页面读出账号邮箱，确认无误；Claude 提交 Claude Session Key，填写充值邮箱并确认授权。全程不需要密码，Claude 也不需要一次性验证码。
2. **校验通过后付款**：Stripe 结账可选支付宝、银行卡或 Apple Pay，按港币扣款，人民币实付以支付宝或银行账单为准；微信扫码按人民币标价付款。**截至 2026-12-28，官网下单页的微信扫码显示「暂不可用」**，请用支付宝、银行卡或 Apple Pay，实际可用的付款通道以下单页为准。
3. **开通到账**：ChatGPT 新开通与 Credits 经 Stripe、支付宝付款后，**只要 1 分钟到账**；微信扫码、ChatGPT 升级订单以及 Claude 全部订单由人工处理，不承诺固定到账时间。

**账号条件**

- 免费账号可以开通任意 ChatGPT 或 Claude 套餐；
- 加购 Credits 要求账号正在订阅 Plus 或 Pro；
- Claude 新开通条件见第 6 节。

**凭证用途**（官网说明）：Session 用于核对订阅和办理本次订单。自动充值所需凭证会限时加密保存，订单记录和网站日志均不写入凭证明文。星桥不会用 Session 修改密码、邮箱或登录方式，也不查看聊天记录。

**退款与质保**（[退款政策](https://xingqiaosub.com/support/refund-policy?utm_source=github&utm_medium=readme&utm_campaign=guide_repo)）

- ChatGPT 未充值成功：核实后全额退款或取消；
- Claude 未开通且账号未被封禁：核实后退款，仅扣除实际发生且无法退回的支付手续费；
- 重复付款：退回多付部分；
- 已经开通：不做无理由退款；充到你提交的登录信息所属的账号后，充错账号不予退款，提交前请核对页面读出的邮箱；
- 订阅质保：在有效订阅期内，非账号自身风控或违规原因导致掉订阅的，核实后按剩余天数退款，或免费补开；
- 账号被 OpenAI / Anthropic 限制或封禁：由官方决定，不在退款范围。

**发票**：可开电子普通发票，开票费为订单金额的 7%，每张最低 ¥50。

**服务边界**：只为你本人的账号开通订阅，不提供注册好的账号或多人共用的账号；星桥与 OpenAI、Anthropic 没有隶属或合作关系。

> **准备下单？** 先看 [套餐与价格](https://xingqiaosub.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=guide_repo)，或直接进入 [ChatGPT Plus 开通页](https://xingqiaosub.com/services/chatgpt-plus?utm_source=github&utm_medium=readme&utm_campaign=guide_repo)、[ChatGPT Pro 开通页](https://xingqiaosub.com/services/chatgpt-pro?utm_source=github&utm_medium=readme&utm_campaign=guide_repo)、[Claude Pro 开通页](https://xingqiaosub.com/services/claude-pro?utm_source=github&utm_medium=readme&utm_campaign=guide_repo)。担心凭证安全，先读 [账号安全说明](https://xingqiaosub.com/support/security?utm_source=github&utm_medium=readme&utm_campaign=guide_repo)。

## 10. 价格表

**星桥订阅公开标价（2026-12-28 核对，人民币/月，以官网 [价格页](https://xingqiaosub.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=guide_repo) 为准）**

| 套餐 | 星桥标价 | Stripe 港币扣款 | 官方参考 |
|---|---|---|---|
| ChatGPT Go | ¥99 起 | HK$125 | $8/月 |
| ChatGPT Plus | ¥165 起 | HK$210 | $20/月 |
| ChatGPT Pro 标准用量（官方 Pro 100） | ¥850 起 | HK$1,050 | $100/月 |
| ChatGPT Pro 高用量（官方 Pro 200） | ¥1299 起 | HK$1,605 | $200/月 |
| ChatGPT Pro 最高用量（官方 Pro 500） | ¥3299 起 | HK$4,065 | $500/月 |
| ChatGPT Credits 500 点 | ¥199 起 | HK$250 | — |
| ChatGPT Credits 1000 点 | ¥349 起 | HK$435 | — |
| Claude Pro | ¥299 起 | HK$375 | $20/月 |
| Claude Max | ¥999 起 | HK$1,235 | $100/月 |
| Claude Ultra（原 Max 20x） | ¥1699 起 | HK$2,095 | $200/月 |

人民币标价包含通道成本，会高于按汇率直接换算的数字。Stripe 结账按包含支付处理费的港币价格扣款，人民币实付以支付宝或银行账单为准，存在一定汇率差。升级按目标套餐全价付款，原套餐不退不抵。

## 11. FAQ

**Q：在中国大陆没有海外卡，怎么开通 ChatGPT Plus？**
A：可以自己准备能通过官方结账的国际卡或商店内购；没有海外卡，也可以用人民币或支付宝，把 Plus 开通到自己已有的账号上。星桥的做法是先粘贴 Session、校验通过后付款，支付宝等 Stripe 付款后只要 1 分钟到账。

**Q：能用支付宝或微信直接付给 OpenAI / Anthropic 吗？**
A：不能。官方结账只接受国际卡，用人民币付款需要经过第三方。

**Q：为什么要交 Session？要密码吗？**
A：星桥不需要密码。ChatGPT 用 Session 代替密码，Claude 用 Claude Session Key。Session 仍然是登录状态，开通完成后建议自己「退出所有会话」让它失效。要求提供密码的平台，建议换一家。

**Q：Claude Session Key 和一次性验证码、API Key 是一回事吗？**
A：不是。Claude Session Key 是登录凭证，提交后不会自动失效；它不是 API Key，也不是一次性验证码。

**Q：付款后多久能用上？**
A：ChatGPT 新开通与 Credits 经 Stripe、支付宝付款后只要 1 分钟到账，刷新账号即可看到订阅。微信扫码、ChatGPT 升级订单以及 Claude 全部订单由人工处理，不承诺固定到账时间。

**Q：开通失败能退款吗？**
A：ChatGPT 未充值成功，核实后全额退款或取消。Claude 未开通且账号未被封禁，核实后退款，仅扣除实际发生且无法退回的支付手续费。详见 [退款政策](https://xingqiaosub.com/support/refund-policy?utm_source=github&utm_medium=readme&utm_campaign=guide_repo)。

**Q：已经在订阅 Plus，还能开通 Pro 吗？**
A：可以升级。ChatGPT Plus 或更低的 Pro 可以升到更高的 Pro 档，不限原来在哪买的。按目标套餐全价付款，原套餐剩余不退不抵。只是 Codex 额度不够，也可以加购 Credits。

**Q：ChatGPT Pro 标准用量、高用量、最高用量怎么选？**
A：标准用量的用量高于 Plus；高用量高于标准用量档；最高用量是三档中用量最高的，含超快模式。先从低档开始，用量不够再升级。

**Q：Claude Pro 国内订阅对账号有什么要求？**
A：新开通需要本人的免费账号，并已在 Claude 通过实名认证；注册地区、验证手机号归属地和日常访问地区保持一致，目前推荐美国。

**Q：Claude Code 要单独买吗？**
A：不用。Claude Code 跟着 Claude Pro / Max / Ultra 订阅走，API 余额是另一套账。

**Q：可以用微信支付吗？**
A：微信扫码是星桥的付款通道之一，按人民币标价付款。截至 2026-12-28，官网下单页显示微信扫码「暂不可用」，请用支付宝、银行卡或 Apple Pay 走 Stripe 结账，以 [下单页](https://xingqiaosub.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=guide_repo) 实际显示为准。

**Q：代充会导致封号吗？**
A：没有人能保证账号一定不会被限制。限制通常和支付、登录环境、使用方式等多个因素有关。只用自己的账号、不交密码、保持登录环境稳定，是基本做法。

## 12. 更新记录

| 日期 | 变更 |
|---|---|
| 2026-12-28 | 按官网当前口径全面更新：价格同步（Claude Pro ¥299 起、Max ¥999 起、Ultra ¥1699 起，Pro 三档改用标准用量 / 高用量 / 最高用量）；下单顺序改为先提交凭证、校验通过后付款；Claude 改为提交 Claude Session Key；到账时效改为 Stripe、支付宝的 ChatGPT 新开通与 Credits 只要 1 分钟，人工订单不承诺固定时间；补充微信扫码当前状态、升级规则、订阅质保与发票；新增 ChatGPT Pro 升级专节 |
| 2026-10-22 | 价格按官网同步：Claude Pro ¥199、Credits 1000 ¥349；升级规则改为按新套餐原价、已付不抵扣 |
| 2026-10-18 | 按「代充」检索意图重排标题与目录；新增 Pro / Max / Codex Credits 专节与核对表 |
| 2026-10-15 | 重写：按星桥官网核对流程、支付方式、退款规则与价格；新增英文摘要 |
| 2026-10-06 | 新增 [docs/session-safety.md](docs/session-safety.md) |
| 2026-09-01 | 初版：四种方式对比、WildCard 停服复盘、FAQ |

---

## English (short version)

**Who this is for**: people in mainland China who want ChatGPT / Claude paid plans on **their own** accounts and have no international card.

**Options**: (1) pay OpenAI / Anthropic directly with an international card; (2) App Store / Google Play in-app purchase; (3) a self-managed virtual card; (4) pay in RMB / Alipay to have the subscription activated on your existing account. Accounts registered by someone else, or shared by several people, are not recommended.

**Credentials**: ChatGPT orders use the browser Session from `chatgpt.com/api/auth/session`; Claude orders use the Claude Session Key, which is a login credential, not an API key or a one-time code. No password is needed. After a ChatGPT order completes, use Settings → Security → Active sessions → "Log out of all sessions" to invalidate the Session. Details: [docs/session-safety.md](docs/session-safety.md).

**Order flow at XingqiaoSub**: submit the credential first; pay only after it passes validation.

**Delivery timing**: new ChatGPT activations and Credits paid via Stripe / Alipay arrive in 1 minute. WeChat QR orders, ChatGPT upgrades and all Claude orders are handled manually, with no fixed delivery time promised. As of 2026-12-28, WeChat QR payment shows as temporarily unavailable on the checkout page.

**Prices (CNY, checked 2026-12-28)**: ChatGPT Go ¥99, Plus ¥165, Pro Standard / High / Max usage ¥850 / ¥1299 / ¥3299, Credits 500 / 1000 ¥199 / ¥349; Claude Pro ¥299, Max ¥999, Ultra ¥1699. Upgrades are charged at the target plan's full price.

**Refunds**: ChatGPT orders that fail to activate are fully refunded after verification. Claude orders that are not activated, where the account is not banned, are refunded minus any payment fee that cannot be recovered.

**XingqiaoSub (星桥订阅)**: https://xingqiaosub.com. **Affiliation**: this repository is maintained by XingqiaoSub.

---

License: [MIT](./LICENSE)
