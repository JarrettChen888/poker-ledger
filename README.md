# 赌神记账本

六人德州扑克公共记账本。**所有人打开都能看，输密码才能改。**

- 新地址（Cloudflare，推荐）：https://poker-ledger.18811282211.workers.dev/
- 旧地址（这个仓库的 GitHub Pages）：已改为自动跳转
- 管理密码：**8888**（进去后 ⚙ 里可改）

## 架构

- 前端：单页应用，由 Cloudflare Worker 从 KV 读取 `app` 直接返回；
- 后端：Cloudflare Worker + KV
  - `GET /ledger` 读账本
  - `POST /auth` 校验密码
  - `PUT /ledger` 改账本（需 `X-Pass` 头，密码正确才写）
  - `POST /password` 改密码
- 数据存在 Cloudflare KV：`ledger`（账本）、`auth`（密码哈希）
- **不需要任何 GitHub Token**，网页上只要密码

## 规则

- 每局只有参与的人填分，赢正输负，合计必须为 0；
- 不参与的人点掉名字，不用填 0；
- 「结算」页按余额算最少几笔转账，点「记一次结清」归零并留记录。
