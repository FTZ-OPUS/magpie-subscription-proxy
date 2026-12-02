---
name: magpie-subscription-proxy
description: 把订阅制 AI 套餐（MiniMax Code、Qoder、智谱 AutoClaw、讯飞 Loomy、Cursor、Zed 等）的额度反代成 OpenAI 兼容 API，供网站、机器人或脚本调用。当用户说"把 XX 订阅的额度反代出来""把套餐额度给网站用""订阅转 API""用 magpie 反代""这个客户端能不能反代""顺便签到领额度"时使用。核心结论：必须用 magpie 的 Docker 版 + provider 插件走 OAuth；抓到的 token 直连端点会被服务端拒绝。另含 headless 下手机验证码登录、cron 自动签到、接进硬编码候选链的老服务三套实战手法。
---

# 订阅额度 → API：magpie 插件路线

把「只能在自己的客户端里用的订阅套餐」变成「任何工具都能调的 OpenAI 兼容 API」。

## 适用场景

- 用户买了某个 AI 的订阅（plan/套餐），想把它接到自己的网站、机器人、脚本里
- 用户提到 magpie / usemagpie.ai / "反代插件" / "把额度搞出来"
- 用户已经试过「抓 token 直连」但报错

## 核心结论（先记住这三条，能省两小时）

1. **抓 OAuth token 直连官方端点 = 必失败**。服务端有路由校验，会返回
   `{"errorCode":50115,"errorReason":"direct_route_not_configured"}`。
   这不是你参数写错了，是它只认自家客户端的签名。别在这上面耗时间。
2. **magpie 二进制版（`--tui`）功能不全**。它只认 API key 型供应商，
   而订阅是 OAuth 登录态。**必须用 Docker 版**（带完整 WebUI + 插件系统）。
3. **正确路径 = 插件**。`magpie plugin add <供应商>`：插件负责 OAuth 登录并发出请求，
   magpie 负责把它变成多账号、可故障转移的 provider。这才是"订阅转 API"的设计意图。

## 操作流程

### 1. 部署 Docker 版（不要用 install.sh 的 --tui）

```bash
docker run -d --name magpie --restart unless-stopped \
  -p 127.0.0.1:3425:3425 \
  -p 0.0.0.0:3430:3430 \
  -e MAGPIE_WEB_KEY=<至少16位> \
  -v magpie-config:/config \
  ghcr.io/yetone/magpie:latest web --addr 0.0.0.0:3430 --no-open
```

- **3425 = 网关**（给本机程序调用，只绑 loopback 即可）
- **3430 = WebUI**（浏览器用；`--addr` 指的是它，别和网关写同一个端口，会自撞）
- 数据全在 `/config` 卷里（provider、key、登录态、插件、用量）

### 2. 装对应的 provider 插件

社区插件命名规律：`@magpie-community/opencode-<name>-auth`

```bash
docker exec magpie magpie plugin add <name>       # 如 minimax
```

- 首次会**自动下载 Bun 运行时**（约 17 秒，装到 `/config/cache/magpie/bun/`），别以为卡住了
- 装完 `magpie plugin list` 会列出该供应商的模型数量和登录状态

**找不到插件时**：让它试 `plugin add <供应商名>`，magpie 会自动解析成社区包名，
报错信息里通常会提示正确的 id。

### 3. headless 登录（设备码，不需要浏览器）

```bash
# 注意：登录 id 常和供应商名不同（minimax → minimax-code / minimax-code-global）
docker exec -d magpie sh -c "magpie plugin login <login-id> > /tmp/login.log 2>&1"
sleep 10
docker exec magpie cat /tmp/login.log     # 拿 device code 链接
```

把链接给用户点。进程在容器里持续轮询，用户确认后自动完成。

**关键细节**：
- 必须用 `docker exec -d`（detached）。用 `timeout` 会杀掉进程，登录永远收不到回调。
- **每次 login 都会生成新的 device code，旧的立刻作废**。给用户的链接必须是最新那条。
- 成功标志：`magpie plugin list` 里显示 `signed in as <账号名>`。

### 3b. 手机验证码型登录（多轮交互，需要技巧）

有些插件（`autoclaw-cn`、`loomy`）是「问手机号 → 发短信 → 问验证码」两轮交互。
`docker exec -d` 的 stdin 是 `/dev/null`，login 会**立刻 EOF 静默退出**。

**可行做法：子 shell 生成输入流 + 标记文件**

```bash
# 1. 起后台进程：先喂手机号，然后循环等待，直到验证码文件就绪
docker exec -d magpie sh -c '
  rm -f /tmp/code_ready
  ( printf "13800138000\n"
    for i in $(seq 1 900); do [ -f /tmp/code_ready ] && break; sleep 1; done
    cat /tmp/code.txt
  ) | magpie plugin login <login-id> > /tmp/login.log 2>&1
'

# 2. 读日志确认短信已发出
docker exec magpie cat /tmp/login.log
# → 验证码已发送到 137****2813 的短信，请输入收到的验证码。

# 3. 用户给码后，写文件 + 打标记
docker exec magpie sh -c "echo 294802 > /tmp/code.txt; touch /tmp/code_ready"

# 4. 等 10~20 秒验证
docker exec magpie magpie plugin list | grep -i <provider>
```

**别用 `tail -f file | login`**：tail 会随父 shell 被回收，管道断掉，login 读不到就退出。

**这套路只适合「短输入」**：

| 登录类型 | headless 可行度 |
|---|---|
| 设备码 / 手机验证码 | ✅ 子 shell 喂码实测成功（AutoClaw、Qoder、Loomy） |
| OAuth 回调粘 URL（几千字符） | ❌ 静默失败，只能走 WebUI（Trae 实测） |

### 3c. 每日签到（能白嫖就别忘了）

很多插件支持 `auth.checkin`（`plugin list` 里能看到 `每日签到` 状态）。
手动签一次：

```bash
docker exec magpie magpie accounts checkin
# ✓ AutoClaw 国内 (Zhipu) 137****2813 checked in today +500 · a 1-day streak
# ✓ MiniMax Code ... checked in today +1000 · a 7-day streak
```

**一条命令签全部账号**，且**幂等**（已签只提示 `already`，不重复领）。

WebUI 里的 `Daily check-in` 开关**改不动**（`POST /api/settings` 返回 200 但不生效，
`PUT` 和各种 toggle 路径全 404，设置也不落盘），所以直接上 cron：

```cron
# 服务器 UTC，北京 10:05 = UTC 02:05。cron 的 PATH 很短，docker 必须写绝对路径
5 2 * * * /usr/bin/docker exec magpie magpie accounts checkin >> /var/log/magpie-checkin.log 2>&1
```

### 4. 生成网关 key 并验证

```bash
docker exec magpie magpie gateway-key add <名字>     # 输出 sk-magpie-key-...
```

```bash
curl -X POST http://127.0.0.1:3425/v1/chat/completions \
  -H "Authorization: Bearer sk-magpie-key-..." \
  -H "Content-Type: application/json" \
  -d '{"model":"<provider>/<Model-Name>","messages":[{"role":"user","content":"测试"}],"max_tokens":50}'
```

**⚠️ 反直觉**：`GET /v1/models` 可能返回 `{"data":[]}` 空列表，
但 `chat/completions` 完全正常。**不要用 models 接口判断是否可用**，直接发一条 chat。
模型 id 从 `magpie provider <id>` 里抄，注意大小写（`MiniMax-M3.1-Flash` 不是小写）。

### 5. 接到下游（以 manim-web 这类多线路站点为例）

三处改动 + 每处留 `.bak`：

1. `.env`：加 `BASE_URL / API_KEY / MODEL / VISION / NAME`
   - **NAME 含空格必须加引号**，否则 `set -a; . .env` 会把后半截当命令执行
     （症状：`M3.1: command not found`）
2. `config.py`：加字段 + `xxx_ready` property（校验 base_url / key / model 三项齐全）
3. `llm.py` 的 `routes()`：`out.append(Route(...))`
   - **插入位置 = 优先级**。想让它当"备用第一名"就插在 primary 之后；
     想当"最后一道"就插在函数末尾（在所有 `if ... ready:` 之后）

改完重启**所有**相关服务（web + 各 worker），逐个 `is-active` + 打健康检查。

### 5b. 接进「候选链硬编码」的老服务

有些下游（比如自己写的客服机器人）虽然从环境变量读配置，但**候选链是写死在代码里的**：

```python
for pfx, label in (
    ("MW_LLM_MAGPIE", "MiniMax-M3.1-Flash备用"),
    ("MW_LLM_LING", "蚂蚁百灵Ling-3.0-VL保底"),
):
    base = env.get(f"{pfx}_BASE_URL")
    ...
```

**只改 `.env` 不生效，必须同时改这个元组。**

要点：
- 找到候选链后，把新线路插进元组（位置 = 优先级，`保底` 那条永远放最后）
- 改完 `python3 -m py_compile` 检查 + 重启服务
- **参数兼容性要先验证**：下游固定发的 payload（如 `reasoning_effort: "none"`）可能与新模型声明的档位不匹配，
  但**实测可能被接受**。先发一条最小请求验证，别凭 model card 就断言不兼容。

**验证新加的那条真的能走**（线上测试通常只打到第 1 条）：

```python
import importlib.util
spec = importlib.util.spec_from_file_location("srv", "/path/to/server.py")
m = importlib.util.module_from_spec(spec)
spec.loader.exec_module(m)          # 有 if __name__ == "__main__" 保护就不会启服务

env = m._load_env()
sub = {k: v for k, v in env.items() if k.startswith("MW_LLM_AUTOCLAW")}
m._load_env = lambda: sub           # 只让候选链剩新线路一条

reply, route = m._call_scnet(m._build_messages("你好", "", []))
print(route, reply[:80])
```

这样测的是**真实代码路径**（含 system prompt、超时、真实 HTTP 请求），又不影响线上访客。

## 坑位清单

| 症状 | 原因 | 解法 |
|---|---|---|
| `direct_route_not_configured` | 拿 token 直连官方端点 | 放弃直连，走插件 |
| `magpie provider add <名>` 报 "needs an API key" | 用的是订阅登录态，不是 API key | 改用 `plugin add` + `plugin login` |
| WebUI 打不开、日志刷 "served by another magpie" | `--addr` 和网关端口写成了同一个 | Web 端口换一个（如 3430），网关留 3425 |
| 服务起不来，日志 `HOME is not set` | systemd 没给 HOME | `Environment=HOME=/root` |
| 登录一直 `authorizing` 没有 token | 接收回调的进程被杀了 | `docker exec -d` 重跑，让用户**重新点新链接** |
| `pgrep -f "xxx login"` 后 SSH 断开 | 匹配到了自己的 shell 命令行 | 用 `pgrep -f "^/绝对/路径"` 锚定开头 |
| `.env` source 报 `xxx: command not found` | 变量值含空格没加引号 | 值加双引号 |
| 补丁脚本 assert 失败 "count != 1" | 同一段文本先插到开头又删中间，变成两份 | **先删后插**，别反过来 |
| `docker exec -d ... login` 立刻 EOF 退出 | detached 的 stdin 是 `/dev/null` | 用 3b 的「子 shell + 标记文件」喂码 |
| `tail -f \| login` 也没反应 | tail 随父 shell 被回收，管道断掉 | 同上 |
| UI 的 Daily check-in 开关打不开 | 设置接口只读，不落盘 | 用 cron 跑 `accounts checkin` |
| cron 里报 `docker: command not found` | cron 的 PATH 很短 | 写绝对路径 `/usr/bin/docker` |
| 插件明明支持 6 个模型却显示 4 个 | 4 是**兜底列表** | 登录后从上游实时拉，会变多 |
| README 里的模型 id 调不通 | 上游改过 id | 用 `magpie provider <id>` 看真实 id |

## 验证清单（交付前逐条过）

- [ ] `magpie plugin list` 显示 `signed in as <账号>`
- [ ] `magpie providers` 显示 `billing: plan`（走订阅额度，不是按量计费）
- [ ] `curl /v1/chat/completions` 用真实模型 id 能返回内容
- [ ] 下游站点重启后 `routes()` 顺序符合预期
- [ ] 下游实际调用一次，日志出现 `[llm] <线路名> ok`
- [ ] 如果这个供应商有签到：`magpie accounts checkin` 能加积分，且已挂 cron
- [ ] 如果下游有硬编码候选链：env 和代码元组**两处**都改了

## 实战案例

| 文档 | 内容 |
|---|---|
| [`references/case-study.md`](./references/case-study.md) | MiniMax Code：两次失败 → 转折点 → 跑通，含全部报错原文 |
| [`references/autoclaw-zhipu.md`](./references/autoclaw-zhipu.md) | 智谱 AutoClaw：8 分钟零重试跑通，每天白拿 500 积分，GLM-5.4 实测数据 |

## 参考

- 官方文档：https://usemagpie.ai/docs/docker ・ https://usemagpie.ai/docs/plugins
- 插件注册表：https://github.com/magpie-community/plugins
