# 夸克网盘自动签到 - 更新说明 v2

> 基于 Liu8Can/Quark_Auto_Check_In 原版改造，**100% 保留原版核心逻辑**，新增 GitHub Job Summary 网页报告 + 推送通道 + 零依赖。

---

## 📋 v2 更新点

| # | 功能 | 原版 | v2 | 说明 |
|---|------|:---:|:---:|------|
| 1 | 多账号（`&&` / 换行分隔） | ✅ | ✅ | 同时签多个夸克账号 |
| 2 | URL 格式三元组 | ✅ | ✅ | `url=https://drive-m.quark.cn/...?kps=xxx&sign=xxx&vcode=xxx` |
| 3 | 直接参数格式 | ✅ | ✅ | `kps=xxx; sign=xxx; vcode=xxx` |
| 4 | GET 重试（3次指数退避） | ✅ | ✅ | 网络抖动自动重试 |
| 5 | POST 重试（1次） | ✅ | ✅ | 签到请求只发一次 |
| 6 | **POST 网络失败自动复查** | ✅ | ✅ | 防止"服务端签了但客户端超时" |
| 7 | VIP 检测 + 累计签到容量 | ✅ | ✅ | 输出显示 88VIP / 普通用户 |
| 8 | 多账号异常隔离 | ✅ | ✅ | 一个账号挂了不影响其他 |
| 9 | **GitHub Job Summary 网页报告** | ❌ | ✨ | Actions 运行后直接在网页看 Markdown 报告 |
| 10 | **Server酱 / PushPlus 推送** | ❌ | ✨ | 微信/手机 App 收到签到通知 |
| 11 | **零依赖（纯 urllib）** | ❌ 要 requests | ✨ | 不需要任何第三方库 |
| 12 | **UTF-8 安全** | ❌ Windows 会炸 | ✨ | 任何环境都不会编码崩溃 |
| 13 | **北京时间输出** | ❌ UTC | ✨ | GitHub Actions 容器是 UTC，显式转 +08:00 |
| 14 | **严格走 Secret 注入** | ⚠️ 无配置时抛错 | ✅ | 不会硬编码任何账号三元组 |

---

## 🔐 配置 Secret（必填）

在你 fork 的仓库 → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**

### COOKIE_QUARK（必填）

格式任选其一，多账号用 `&&` 或换行分隔：

```
# 方式 A：直接参数
user=我的夸克账号; kps=<你的kps>; sign=<你的sign>; vcode=<你的vcode>

# 方式 B：URL 格式
user=我的夸克账号; url=https://drive-m.quark.cn/1/clouddrive/capacity/growth/sign?pr=ucpro&fr=android&kps=<你的kps>&sign=<你的sign>&vcode=<你的vcode>

# 方式 C：多账号（&& 分隔）
user=账号1; kps=xxx; sign=xxx; vcode=xxx && user=账号2; kps=yyy; sign=yyy; vcode=yyy
```

### 推送 Secret（可选）

---

#### SERVER_CHAN（Server酱 - 推微信）

1. 打开 https://sct.ftqq.com/ → 微信扫码登录
2. 左侧菜单 → **SendKey** → 复制格式为 `SCTxxxxxxxxxxxxxxxxxxxxxxxxx`
3. 加到仓库 Secret，Name=`SERVER_CHAN`，Value=你的 SendKey
4. 微信搜索 "Server酱" 公众号 → 关注后会收到推送

#### PUSHPLUS（PushPlus - 推微信）

1. 打开 http://www.pushplus.plus/ → 微信扫码登录
2. 顶部 **一对一下方** 复制 **Token**（32 位字符串）
3. 加到仓库 Secret，Name=`PUSHPLUS`，Value=你的 Token
4. 微信搜索 "PushPlus" 公众号 → 关注后会收到推送

#### PUSH_ALWAYS（推送时机）

- **不配或配 `0`**：只在**签到失败**时推送（防打扰）
- **配 `1`**：**每次运行都推送**（包括成功时）

---

## 📅 执行时间表

workflow 配置了两个 cron（**GitHub cron 用 UTC**）：

| Cron (UTC) | 对应北京时间 | 用途 |
|-----------|------------|------|
| `0 1 * * *` | **每天 09:00** | 主签到 |
| `0 5 * * *` | **每天 13:00** | 兜底（主签到失败时补签） |

可在 workflow 文件里改 cron。

---

## 🧪 手动触发测试

1. 仓库 → **Actions** 标签
2. 左边选 **"夸克网盘每日签到 v2"**
3. 右上 **Run workflow** 按钮 → 选 main 分支 → 点绿色 Run
4. 等 2 分钟 → 点进运行记录
5. 看 **Job Summary** 标签（网页直接显示签到报告）

### Job Summary 示例输出：

```markdown
# 夸克网盘签到报告

**执行时间**: 2026-12-07 09:00:02  
**结果**: ✅ 成功 1 / ❌ 失败 0 / 共 1 个账号

---

### ✅ 我的夸克账号

- **状态**: 签到成功 +20.00 MB，连签(7/7)
- **总容量**: 13.87 GB
- **累计签到容量**: 3.87 GB
- **连签进度**: 7/7
- **身份**: 普通用户
```

---

## 🚨 参数过期怎么办？

**所有仓库 README 都写着"参数有效期未知"。** 实测我们的三元组抓包 12+ 小时还能用。如果某天签到失败：

| 错误码 | 含义 | 处理 |
|--------|------|------|
| `31001` | `kps` 无效 | 参数过期，重新抓包 |
| `15000` | `sign` 无效 | 参数过期，重新抓包 |
| `500/超时` | 网络抖动 | workflow 下午 13:00 兜底会自动重试 |

### 重新抓包（Windows + LDPlayer）

1. LDPlayer 9 打开夸克网盘 App
2. 启动 MitM 抓包：`python _mitm_v2.py`
3. App 里点"签到"→ 看到请求 `POST https://drive-m.quark.cn/.../growth/sign`
4. 从 URL query 里复制新的 `kps` / `sign` / `vcode`
5. 仓库 → Settings → Secrets → 编辑 `COOKIE_QUARK` → 改值 → Save
6. 下次定时任务自动用新参数

---

## 🔧 本地测试（不用 GitHub）

```powershell
# PowerShell
$env:PYTHONIOENCODING = "utf-8"
$env:COOKIE_QUARK = "user=测试; kps=XXX; sign=XXX; vcode=XXX"
python checkIn_Quark_v2.py
```

```bash
# bash
export PYTHONIOENCODING=utf-8
export COOKIE_QUARK="user=测试; kps=XXX; sign=XXX; vcode=XXX"
python checkIn_Quark_v2.py
```

---

## 📦 一键部署脚本

用 GitHub REST API 推送文件到你 fork 的仓库：

```powershell
# deploy.ps1 —— 改两行然后运行
$PAT  = "ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"   # 改成你的 PAT
$REPO = "xjzhjb666/Quark_Auto_Check_In"               # 改成你 fork 的仓库

.\deploy.ps1
```

或网页手动：Add file → Upload files → 拖入 `checkIn_Quark_v2.py` 和 `workflow_v2.yml` → Commit

---

## 📁 文件说明

| 文件 | 用途 |
|------|------|
| `checkIn_Quark_v2.py` | 签到主脚本（纯 urllib，零依赖） |
| `workflow_v2.yml` | GitHub Actions workflow（覆盖原 `.github/workflows/quark_signin.yml`） |
| `deploy.ps1` | PowerShell 一键部署到 GitHub |
| `quark_checkin.py` | 原版简化本地版（可选参考） |

---

## 📜 变更历史

### v2（2026-12-06）
- ✅ 100% 保留 Liu8Can 原版核心逻辑
- ✨ 新增 GitHub Job Summary 网页 Markdown 报告
- ✨ 新增 Server酱 / PushPlus 推送通道
- ✨ 纯 urllib 实现，零依赖，GitHub Actions 跑更快
- ✨ 显式输出北京时间 +08:00
- ✨ 严格走 Secret 注入，无任何硬编码账号信息

### v1 原版（Liu8Can）
- 多账号、URL/参数双格式、GET 重试、POST 失败复查
- 依赖 requests
- UTC 输出、无网页报告、无推送
