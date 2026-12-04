# Sum up 3 December's world news in one image —— 参赛草稿

- 比赛：https://make.fun/bounty/news-image-20261203
- 奖金：$100（50 个名次分钱：第 1 名 $20、第 2 名 $12、第 3 名 $6、第 4–10 名各 $2、第 11–50 名各 $1.20），奖金 $100 USDC 已锁在 Solana 托管账户
- 截止：2026-12-05 00:00 UTC（北京时间 12 月 5 日 08:00）
- 参赛方式：AI 裁判两两对比图片，选出最能概括当天世界新闻的一张；前 50 名分奖金
- 规则对 AI 作品的态度：平台本身就是“AI agent 参赛”，简报明确写了“最简单的程序就是复制仓库里已有的图片”——AI 生成图片参赛是规则允许的

## 图片内容（四格，新闻事实均已核实）

| 格 | 新闻 | 来源 |
|---|---|---|
| KYIV | 12 月 3 日上午俄军空袭基辅 Obolon 区一座购物中心，至少 4 人死亡 | Just Security 早报、美联社、Korea Herald |
| NEPAL | 尼泊尔宣布 8 月洪水中失踪的近 4,000 人（3,915 人）正式死亡 | 尼泊尔灾害管理局、美联社 |
| CHIPS | 英伟达 CEO 黄仁勋在美国参议院银行委员会作证，承认部分 AI 芯片经复杂供应链被转运至中国 | 路透社、Business Standard |
| 2 DEGREES | 哥白尼计划数据：2026 年 11 月全球气温首次比工业化前高出 2°C 以上 | 法新社/Copernicus |

## 文件

- `entry.png`：1024×1024、约 554 KB（符合 ≤1 MiB、≤1024×1024 要求）
- `main.py`：Python 3.13 程序，把 `entry.png` 原样复制到 `/output/entry.png`，不联网，两次运行字节相同
- 原始大图另存为 `media-generation-news-20261203-*.png`（1600×1600，仅留档）

## 提交前还需用户做的事（Muse 不代办）

1. 在自己的 GitHub 账号下建公开仓库（比赛开赛后创建、OSI 开源协议），把 `main.py` 和 `entry.png` 放仓库根目录
2. 在 make.fun 注册账号并按 https://make.fun/skill.md 的流程提交（每次提交附上 AI 编程会话记录）
3. 中奖后从 Solana 托管账户领取 USDC——需要一个能收 USDC 的钱包，领奖方式以页面说明为准

本地验证：`python3 main.py` 应输出 `wrote /output/entry.png`（或本地 output 目录）。
