# SakuraFRP Auto Checkin

话不多说，直接上图：

<table>
  <tr>
    <td><img width="100%" alt="稳定签到成功" src="https://github.com/user-attachments/assets/34c9ce9a-95ad-49c5-81be-1aadfe69b91c" /></td>
    <td><img width="100%" alt="多轮失败重试" src="https://github.com/user-attachments/assets/e543e7f3-524a-466c-bdcf-6c7ffe9f713c" /></td>
    <td><img width="100%" alt="推送内容展示" src="https://github.com/user-attachments/assets/7d6f766a-cfe0-497c-8a6d-ccd1ea0f4623" /></td>
  </tr>
  <tr>
    <td align="center">（a）稳定签到成功</td>
    <td align="center">（b）多轮失败重试</td>
    <td align="center">（c）推送内容展示</td>
  </tr>
</table>

---

稳定版 SakuraFRP 自动签到脚本，支持：

- Playwright 自动化登录与签到
- 九宫格/滑块验证码处理
- 单次执行内多轮重试
- 随机时间签到（指定时间 ±30 分钟内随机取秒级时间点，避免固定时刻被识别为机器行为）
- 成功/失败推送通知（Bark + Telegram，已移除邮件通知）
- 本地运行 + GitHub Actions 每日定时运行

原始项目参考链接：

- https://github.com/RyanStarFox/SakuraFRP_Auto_AI_check

## 1. 功能概览

当前版本重点在稳定性：

- 严格签到成功判定，避免误报
- 登录状态二次确认与自动补登录
- 18+ 弹窗自动处理
- 验证码失败自动重试
- 失败退出码正确返回，便于调度层重试

## 2. 项目结构

```text
.
├── main.py                  # 主程序
├── ai_service.py            # AI 能力封装
├── logger.py                # 日志记录器
├── requirements.txt         # Python 依赖
├── env.example              # 环境变量模板
├── run_checkin.sh           # 本地/服务器执行脚本（含外层重试）
├── run_scheduled.sh         # 本地每分钟探测随机时间并触发签到
├── generate_random_time.sh  # 本地随机时刻生成脚本
├── logs/                    # 运行日志
└── .github/workflows/       # GitHub Actions 工作流
```

## 3. 本地运行

### 3.1 安装依赖

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
playwright install chromium
```

### 3.2 配置文件

1. 复制环境变量模板

```bash
cp env.example .env
```

2. 创建账号文件 `account.txt`

```text
第一行: 用户名
第二行: 密码
```

### 3.3 手动执行

```bash
source .venv/bin/activate
python main.py --both
```

### 3.4 本地定时（随机时间）

本地定时由两个脚本配合完成：

1. `generate_random_time.sh`：在窗口开始前抽签，把当天的随机时间（秒级）写入 `random_time_YYYY-MM-DD.txt`
2. `run_checkin.sh`：每分钟被 cron 拉起，匹配到当天的随机时间则等待到目标秒点并执行签到，否则静默退出

`crontab -e` 示例（签到时间为 `SCHEDULE_TIME=08:00`，窗口 07:30–08:30）：

```cron
# 每天 07:20 抽签（必须早于窗口开始，即早于 07:30）
20 7 * * * /path/to/generate_random_time.sh >> /path/to/logs/cron.log 2>&1
# 每分钟探测，非目标时间静默退出
* * * * * /path/to/run_checkin.sh
```

随机时间的计算逻辑：

- 窗口为 `SCHEDULE_TIME ± 30 分钟`（分钟粒度），再在 0–59 中随机取秒，得到 `HH:MM:SS`
- 窗口越界时会被裁剪到 00:00–23:59（如 `SCHEDULE_TIME=00:10` 时窗口为 00:00–00:40）
- 脚本确认分钟匹配后会 `sleep` 到目标秒数再执行；当天执行成功后写锁文件，重试失败则不清锁，避免重复签到

## 4. 关键配置

在 `.env` 中常用配置如下：

- `SCHEDULE_TIME`: 目标签到时间（`HH:MM`），实际在 ±30 分钟内随机秒点执行
- `NOTIFY_ENABLED`: 推送通知总开关
- `NOTIFY_POLICY`: 推送策略（`none` / `failure_only` / `change` / `all`）
- `BARK_KEY`: Bark 推送设备 Key（留空 = 不用 Bark；默认即用官方服务端）
- `BARK_SERVER`: 可选，自建 Bark 服务端才需修改（默认 `https://api.day.app`）
- `TELEGRAM_ENABLED` / `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID`: Telegram 推送
- `ZHIPU_API_KEY`: 智谱 API Key
- `ZHIPU_MODEL_VISION`: 验证码视觉模型（默认 `glm-4.6v-flash`）
- `ZHIPU_MODEL_VISION_FALLBACK`: 视觉备用模型（默认 `glm-4v-flash`，主模型 429/1305 时自动切换）
- `ZHIPU_MODEL_TEXT`: 语义匹配文本模型（默认 `glm-4.7-flash`）
- `ZHIPU_MODEL_VISION`: 视觉模型（默认 `glm-4.6v-flash`）
- `ZHIPU_MODEL_VISION_FALLBACK`: 视觉备用模型（默认 `glm-4v-flash`，主模型返回 429/1305 时自动切换）
- `ZHIPU_MODEL_TEXT`: 文本模型（默认 `glm-4.7-flash`）
- `AI_CALL_MAX_RETRIES`: AI 调用失败重试次数
- `AI_CELL_WORKERS`: 九宫格逐格识别并发数（建议 2-4）
- `USE_STATE_CACHE`: 是否复用 state 登录态（推荐 `false`）
- `CAPTCHA_EXTRA_ROUND_ENABLED`: 验证码额外重试开关
- `CAPTCHA_EXTRA_ROUND_ATTEMPTS`: 验证码额外重试次数
- `CHECKIN_MAX_RETRIES`: 外层重试次数（建议 5）
- `CHECKIN_RETRY_INTERVAL_SECONDS`: 外层重试间隔秒数（建议 30）

### 4.1 验证码识别策略

九宫格识别按以下顺序推进，任一步命中即提交：

1. 等待格子图片真正加载完成（`img.complete` + 容器不透明度稳定）后再截图
2. 整图直选：把完整九宫格交给视觉模型，一次返回命中编号
3. 回退逐格识别：切成 9 张单格图并发识别，再交文本模型做语义裁决
4. 兜底名称匹配：目标与格子描述互为子串即命中
5. 提交后校验，出现“验证失败”文案立即刷新换题，不浪费重试轮次

### 4.2 推送通知策略

项目已移除邮件通知（不再依赖 yagmail/SMTP），改为 Bark + Telegram 双通道推送，内容格式保持一致（标题 + 正文纯文本）。

用 `NOTIFY_POLICY` 控制打扰程度（旧变量名 `EMAIL_NOTIFY_POLICY` 仍兼容）：

| 取值 | 行为 |
| --- | --- |
| `none` | 从不推送 |
| `failure_only` | **默认**，仅最终失败时推 |
| `change` | 最终失败 + 当天首次签到成功；“今日已签到”不推 |
| `all` | 每次运行都推（旧行为） |

另外两点：

- 单次运行最多发一次通知（Bark 与 Telegram 各一条，内容相同），失败通知与连续失败告警不重复轰炸
- 渠道是「填了才推」：`BARK_KEY` / `TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID` 留空则不推送，也不报错；两个都留空则整体静默跳过
- 已配置的渠道发送失败会记 `[WARNING]` 日志，但不影响签到主流程，且不会消耗本次运行的通知额度

## 5. GitHub Actions 部署

仓库内已提供工作流：

- 文件: `.github/workflows/checkin.yml`
- 触发方式:
  - 每天定时执行
  - 手动触发（workflow_dispatch）

### 5.1 定时说明

GitHub Actions 使用 UTC 时区。

- cron 固定提前触发：`20 3 * * *`（= 北京时间 11:20）
- 随后由工作流内的 `Randomized Schedule Delay` 步骤在 `SCHEDULE_TIME ±30 分钟` 内随机取一个秒级时间点并 `sleep` 到该时刻
- `SCHEDULE_TIME` 可通过仓库 `Settings -> Secrets and variables -> Actions -> Variables` 覆盖（默认 `12:00`）；若 cron 启动延迟导致目标时间已过，则立即开始签到
- Job 超时设为 120 分钟，足够覆盖最长 70 分钟的等待

### 5.2 需要配置的 Secrets

在 GitHub 仓库 `Settings -> Secrets and variables -> Actions` 中添加：

- `SAKURA_USERNAME`
- `SAKURA_PASSWORD`
- `ZHIPU_API_KEY`
- `BARK_KEY`（可选，留空 = 不推 Bark）
- `TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID`（可选，留空 = 不推 Telegram）
- `BARK_SERVER`（可选，仅自建服务端才需改）
- `HTTP_PROXY` (可选)

可选 Variables：`SCHEDULE_TIME`、`NOTIFY_POLICY`、`BARK_SERVER`、`BARK_GROUP`、`TELEGRAM_MESSAGE_THREAD_ID`、
`ZHIPU_MODEL_VISION`、`ZHIPU_MODEL_VISION_FALLBACK`、`ZHIPU_MODEL_TEXT`。

其中文字/视觉模型不填则用默认值（`glm-4.6v-flash` / `glm-4v-flash` / `glm-4.7-flash`）；
想换模型（比如视觉换成 `glm-4.5v`、文本换成 `glm-4.5`）只需在 Variables 里加同名变量，不需要改代码。
工作流会在安装依赖后跑 `Verify Dependencies` 步骤，先自检 Pillow/playwright/zhipuai 等依赖并打印当前使用的模型名。

工作流会基于这些 Secrets 动态生成运行时的 `.env` 和 `account.txt`。

### 5.3 首次验证

1. 打开 Actions 页面
2. 手动运行 `SakuraFRP Daily Check-in`
3. 检查 Job 日志
4. 下载 artifacts 查看 `logs/` 与截图
5. 确认 Bark / Telegram 推送是否正常

## 6. 安全建议

- 不要把 `.env`、`account.txt`、`state.json` 提交到 Git
- 不要在 Issue/日志中粘贴明文密钥
- 建议定期轮换 API Key、Bark Key 与 Telegram Bot Token

## 7. 故障排查

### 7.1 验证码连续失败

- 增大 `CHECKIN_MAX_RETRIES`
- 增大 `CAPTCHA_EXTRA_ROUND_ATTEMPTS`
- 检查网络代理连通性

### 7.2 推送未收到

- Bark：确认 `BARK_KEY` 正确（默认走官方 `https://api.day.app`，自建服务端才需改 `BARK_SERVER`），且手机已安装 Bark App 并允许通知
- Telegram：确认 `TELEGRAM_BOT_TOKEN` 与 `TELEGRAM_CHAT_ID` 匹配（Bot 需先被拉起会话），群组需把 Bot 加入
- 查看日志中 `Bark 推送失败` / `Telegram 推送失败` 报错（已移除邮件通道，不再有 SMTP 相关报错）
- 注意 `NOTIFY_POLICY` 默认 `failure_only`：成功且非首次签到时不会推送，这是预期行为

### 7.3 Actions 执行失败

- 检查 Secrets 是否配置完整
- 检查 Playwright 依赖安装日志
- 下载 artifacts 查看 `logs/checkin_YYYY-MM-DD.log`

## 8. 免责声明

本项目仅用于个人学习与自动化实践。请遵守目标网站服务条款与当地法律法规。
