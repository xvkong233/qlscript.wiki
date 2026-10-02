# qlscript Wiki

[qlscript](https://github.com/xvkong233/qlscript) —— 青龙面板脚本集（订阅自动创建定时任务）

## 教程索引

- **[Cookie 获取教程](Cookie获取教程)** —— BAIDUWP_COOKIE 环境变量的获取方法：BDUSS/STOKEN 详细步骤、多账号、失效处理与安全提醒

## 脚本清单

| 脚本 | 任务名 | 默认定时 | 环境变量 |
|---|---|---|---|
| baidu_netdisk.py | 百度网盘多合一签到 | `30 8 * * *` | `BAIDUWP_COOKIE` |

## 快速开始

1. 青龙 → 订阅管理 → 创建订阅：`https://github.com/xvkong233/qlscript.git`（分支 main，自动创建任务开启）
2. 依赖管理 → Python3 → 安装 `requests`
3. 环境变量 → 新建 `BAIDUWP_COOKIE`（多账号可用 `BAIDUWP_COOKIE_1`、`BAIDUWP_COOKIE_2` ... 轮询），值按 [Cookie 获取教程](Cookie获取教程) 获取；可选 `BAIDUWP_DELAY` 设定每日随机延迟上限（分钟，默认 10，每天实际执行时间不同）
4. 运行订阅，任务列表自动出现「百度网盘多合一签到」
