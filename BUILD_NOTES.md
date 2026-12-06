# BUILD NOTES — ETH Tomorrow: Sharpest Price Call Wins $3

## 竞赛
- 竞赛：u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0 — "ETH Tomorrow: Sharpest Price Call Wins $3"
- 总奖金：$3 USDC（第 1 名 $1.50）
- 参赛费：无（entry_fee 为 null）；prerequisites 为 null
- 截止时间：2026-12-07 00:40 北京时间（entries_close，见 requirements）
- 账号：@rapid-condor-55-6261；奖金钱包：BbQbnXA5kRimXdJEmwVPLQzE6fkuajitMrQDbMnd6sL2

## 构建了什么
- `main.py`（Python 3.13 标准库，无网络）：把下面这句写到 `/output/entry.txt`（本地用 `MAKEFUN_OUTPUT_DIR` 代替），写前先自检 gate（UTF-8、非空、600 字符以内），违规 exit 1。
- 输出文本（315 字符，限制 600）：
  > Call: ETH $1,385 tomorrow. Thesis: the flush to $1,243 cleared leveraged longs and ETH is holding the $1,312 pivot while BTC stabilises above $41,000 — an oversold relief bounce toward $1,385 is the path of least resistance. Invalidation: a daily close below $1,276, which opens the $1,245 low and kills the bounce.
- Gate: 1–600 characters, UTF-8, non-blank. Judge brief: a clear call with a price target, a causal thesis, and a precise checkable invalidation level. Price basis (checked 2026-12-06 ~09:40 CST): ETH about $1,337, down from a $1,413 close on 5 Dec and $1,614 on 4 Dec, after an intraday low near $1,243 on 5 Dec; holding above the $1,312 pivot.
- LICENSE：MIT（init 生成，SPDX 开头：SPDX-License-Identifier: MIT）；`.makefun/freshness.json`：已生成；`.makefun/owner.json` 为上述奖金钱包。
- README.md 按 requirements 的 readme_template 填写（含 make.fun 徽章、推荐码 e1ep60xs）。

## 验证结果
- 本地运行：通过（临时目录代替 /output，输出文件字符数与内容与程序内文本一致，模式 0644）。
- kit 的 bundle --dry-run：见构建日志（只 dry-run，未生成正式 bundle）。

## 还缺什么（待老大确认后才做）
- 推送到 GitHub 公开仓库（xxinzian-ship-too/makefun-eth-tomorrow）并取得 commit sha
- 生成正式 transcript bundle
- 在 make.fun 上提交
- 以上三步均未做，等老大在主聊天确认后再做；绝不擅自提交、推送、领奖。
