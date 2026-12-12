# X 中文AI+币圈爆款数据（给 AI 做帖子用）

固定链接（每天两轮，约 08:38 与 19:38 Asia/Shanghai 更新）：

- 数据 JSON：https://yuex88.github.io/x-viral/latest.json
- 本说明：https://yuex88.github.io/x-viral/README.md

## 数据是什么

- 账号池 16 个中文 AI + 币圈 X 大号（卡兹克、歸藏、宝玉、CZ、何一、孙宇晨、ai姨、余烬、吴说、PANews、Foresight、Odaily、深潮、律动等），每天未登录只读扫主页。
- `hot_posts`：近 36 小时超阈值爆款帖（个人号浏览≥5万/点赞≥500/回复≥300，媒体号门槛翻倍），含作者、要点、回复/转发/点赞/浏览、原帖链接。
- `trending_worldwide_trial`：全球趋势话题（第三方镜像，非 X 官方榜）。
- `pool`：账号池名单与核对状态。`daily` 字段为正式日扫结果（首轮 2026-12-13 早上）。

## 给另一个 AI 的用法

把下面这段发给它即可：

> 先抓取 https://yuex88.github.io/x-viral/latest.json ，这是 X 中文AI+币圈爆款帖每日数据。基于 hot_posts 里的真实帖子和互动数据做帖子：引用数字注明数据时点（meta.updated_at），数字是抓取时页面显示值不要换算成精确数，要点是概括、引用原文先打开 url 核对，不要编造数据里没有的帖子或数字。

## 口径

- 未登录抓取，数字为抓取时 X 主页实显值；收藏数主页不显示。
- 未登录拿不到 X 官方趋势/For You/搜索 Top，趋势话题来自第三方镜像站并已注明。
- 本页只含公开帖子与公开账号信息。
