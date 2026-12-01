---
name: magpie-subscription-proxy
description: 把订阅制 AI 套餐（MiniMax Code、Cursor、Zed 等）的额度反代成 OpenAI 兼容 API，供网站或其他工具调用。当用户说"把 XX 订阅的额度反代出来""把套餐额度给网站用""订阅转 API""用 magpie 反代"时使用。核心结论：必须用 magpie 的 Docker 版 + provider 插件走 OAuth，直接用抓到的 token 调端点会被服务端拒绝。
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

## 验证清单（交付前逐条过）

- [ ] `magpie plugin list` 显示 `signed in as <账号>`
- [ ] `magpie providers` 显示 `billing: plan`（走订阅额度，不是按量计费）
- [ ] `curl /v1/chat/completions` 用真实模型 id 能返回内容
- [ ] 下游站点重启后 `routes()` 顺序符合预期
- [ ] 下游实际调用一次，日志出现 `[llm] <线路名> ok`

## 参考

- `references/case-study.md`：MiniMax Code 的完整实战（失败路径 → 成功路径）
- 官方文档：https://usemagpie.ai/docs/docker ・ https://usemagpie.ai/docs/plugins
