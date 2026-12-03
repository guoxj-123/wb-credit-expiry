---
name: wb-credit-expiry
slug: user-35797024-wb-credit-expiry
displayName: 积分临期查询
display_name: 积分临期查询
display_name_en: WorkBuddy Credit Expiry Check
description: 查询 WorkBuddy 账号中即将过期的积分，按到期时间升序输出一句话结论与表格（含「剩余时长」列），可指定天数窗口。当用户问「哪些积分快过期」「一周内到期的积分」「积分还能用多久」「余额什么时候清零」「有多少积分要作废」时使用。只读查询，不改动账号任何状态。
description_zh: 查即将过期的积分，按到期时间排序，输出结论与含剩余时长的表格
description_en: List credits expiring within a given window, sorted by expiry, with a remaining-time column
category: 办公效率
version: "1.0.0"
license: MIT
author: 看见星光
---

# 积分临期查询

读本机 WorkBuddy 登录态，查出每条积分包的到期时间与剩余量，列出指定天数内即将过期的部分。
**纯只读**：只发两个查询请求，不签到、不领取、不改任何状态。

脚本是单文件、仅标准库，不依赖其他 skill：

```
<skill>/scripts/credit_expiry.py
```

`<skill>` 默认 `%USERPROFILE%\.workbuddy\skills\wb-credit-expiry`。

## 一、前置

1. 本机登录过 WorkBuddy 桌面端（凭据文件由客户端写出，脚本只读取本机这份）。
2. 有 Python 3，任意版本，无需安装任何包。

## 二、执行

```bash
python "<skill>/scripts/credit_expiry.py"
python "<skill>/scripts/credit_expiry.py" --days 3
python "<skill>/scripts/credit_expiry.py" --json
```

| 参数 | 作用 |
|---|---|
| 无参数 | 默认查 7 天内到期 |
| `--days N` | 改窗口天数，支持小数（如 `2.5`） |
| `--json` | 输出结构化结果，含每笔的 `hours_left`、`includes_paid` 与对账异常 |

**天数怎么定**：用户没提就用默认 7 天；提了就以用户说的为准，换算成 `--days` 传入，不要自作主张改成默认值。

| 用户说法 | 传参 |
|---|---|
| 「今天」「明天」到期的 | `--days 1` / `--days 2` |
| 「两三天」「这几天」 | `--days 3` |
| 「一周内」「这周」（没给具体日期） | 不传，用默认 7 |
| 「半个月」 | `--days 15` |
| 「月底前」 | 按「现在到月底还有几天」算出数字再传，不要固定 30 |

窗口按小时滚动：`--days 7` 指「从现在起 168 小时内」，不等于「到本周日」。用户说「这周内」而语境明显指自然周时，按「本周日减现在」折算天数。

默认输出即最终产物，形如：

```
7 天内到期：823.42 积分，共 17 笔。

| 到期时间 | 剩余时长 | 剩余积分 | 来源 |
|---|---|---|---|
| 2026-12-05 07:13 | 1 天 18 小时 | 43.53 | Buddy 加油站签到 |
| 2026-12-05 09:00 | 1 天 19 小时 | 9.00 | 成长计划奖励 |
| 2026-12-06 07:55 | 2 天 18 小时 | 100.00 | Buddy 加油站签到 |

说明：到期后未用完的部分清零，建议优先消耗；当前账号可用积分合计（示例值）。
```

## 三、怎么汇报

**把脚本输出原样交给用户**：一句结论 + 表格 + 一行说明。不要重算总分、不要四舍五入成整数、不要自行删减行——数字是服务端账实，改一个就对不上。

用户只问「有没有要过期的」，可只给结论那一句；问「哪些」，就带整张表。

## 四、错误处置

| 现象 | 含义 | 处置 |
|---|---|---|
| `未找到 WorkBuddy 登录凭据` | 本机没登录过，或凭据文件被删 | 打开桌面端登录一次，再跑 |
| `凭据处理失败：...` | 凭据格式不被支持，或客户端运行时不可用 | 更新客户端后重试；仍失败说明该版本加密格式未支持 |
| `查询失败：HTTP 401` | 服务端拒绝认证 | 重新登录后重试一次，不要连续重试 |
| `查询失败：HTTP 404` | 接口路径变了 | 接口非公开，说明客户端版本更新过，需重新确认端点，不要盲改参数 |
| `对账异常：有 N 个包的余额与汇总对不上` | 分页或口径异常 | 结果可能不完整，如实告知用户，不要自行补数 |

退出码：`0` 正常（含「没有即将到期的积分」）；`1` 认证或接口问题；`2` 环境问题。

## 五、边界

- 只读。不发任何写请求，不会影响签到、领取或任务状态。
- 只读本机凭据，不内嵌、不传输密钥，不打印 access token。
- 一人一机一账号；不用于查询他人账号。
- 接口来自客户端逆向，非公开能力，客户端升级后可能失效；失效时先确认端点是否变化，不要靠改参数硬试。
- 免费包条目会随签到持续增加，脚本按 `TotalCount` 分页拉全，不会只取第一页。
- 付费包查询失败时结果只含免费包，脚本会在表格下方单列一行说明，转述时不要省略这一行。

## 六、数据来源

先 `POST /billing/meter/get-user-resource-summary` 取包清单，再按返回的 `PackageCodes`
分别查 `POST /billing/meter/get-user-resource-free-packages` 与 `…-paid-packages` 拿逐包明细
（两类字段结构一致，不带 `PackageCodes` 服务端会返回 400）。免费包是主功能，拉不到即报错；
付费包查询失败只降级为「本次不含付费包」，不影响免费包结果。

到期时间取 `DeductionEndTime`，缺失时依次回退 `ExpiredTime`、`CycleEndTime`；
剩余量取 `CycleCapacityRemainPrecise`；来源取 `AccountAttributes` 里的 `grantReason`
（人话标签，如「Buddy 加油站签到」「成长计划奖励」），缺失时回退 `grantSource`，再回退包名。

凭据解析与网络层取自 `88lin/workbuddy-auto-signin`（MIT），未改逻辑。本地分发包内附 `LICENSE` 文件；平台上架包不含该文件，许可不变。
