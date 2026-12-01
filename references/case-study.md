# 实战复盘：把 MiniMax Code 套餐额度反代成网站可用的 API

> 2026-12-01，一台 4 核 3.8G 的香港服务器。目标：给自建的数学动画网站加一条"保底线路"，
> 用的是已付费的 MiniMax M Plan 套餐（不想再按量付费）。

## 需求

网站（manim-web）已经接了 9 条 LLM 线路，但都是按量计费或免费额度。
用户想加一条**走订阅套餐**的保底线：`MiniMax-M3.1-Flash`。

难点：MiniMax Code 的额度绑在 CLI 的 OAuth 登录态上，官方并不提供"把套餐变成 API"的入口。

---

## 第一次尝试：直接拿 OAuth token 调官方端点（失败）

思路很直接——登录态存在本地，token 就在文件里，拿它当 Bearer 直接打接口不就行了？

### 摸清调用方式

从 CLI 的配置和代码里逆出真实调用参数：

```
协议      Anthropic Messages（npm: @ai-sdk/anthropic），不是 OpenAI 格式
端点      https://agent.minimaxi.com/mavis/api/v1/llm/v1
模型名    MiniMax-M3.1-Flash（大写）
请求头    Authorization: Bearer <mmoat_ token>
          x-app: cli
凭证      ~/.minimax/auth/prod/cn/mcode-public/auth.json
          accessToken = mmoat_...  refreshToken = mmort_...
```

### 结果

OpenAI 格式、Anthropic 格式、`.cn` 域名、`.com` 域名，四种组合全试了，返回一模一样：

```json
{"error":"open platform service unavailable, please retry",
 "errorCode":50115,
 "errorReason":"direct_route_not_configured"}
```

**判读**：这不是参数错误。`direct_route` 说明服务端在检查「这个请求是不是我自家客户端发的」，
第三方拿着合法 token 直连也会被路由层挡下来。

**教训一**：**订阅类服务的端点，通常只认自家客户端的签名，token 合法 ≠ 可以随便调。**

顺便试了抓 debug 日志看完整请求头——日志只记业务事件，不记 HTTP 细节，走不通。

---

## 第二次尝试：装 magpie，但装错了版本（失败）

magpie 是"把各种订阅汇成一个池"的网关，看起来正合适。

```bash
curl -fsSL https://usemagpie.ai/install.sh | sh -s -- --tui
```

装完 `magpie provider add minimax sk-xxx`，它回：

```
magpie: MiniMax needs an API key
```

`magpie providers` 永远是 `no providers yet`；`~/.config/magpie/logins.json` 根本不存在。

**判读**：这个 `--tui` 装的是**纯终端构建**，只实现了「API key 型供应商」。
订阅登录态在它眼里不存在。

**教训二**：**magpie 有两个形态——二进制/终端版 和 Docker 版。
"登录即供应商"（Claude Code / Codex / Copilot 那一套）和"插件"能力，只有 Docker 版有完整实现。**

期间还踩了几个部署坑（都在 `SKILL.md` 的坑位表里）：
- `--addr` 和网关端口写成同一个 → 日志刷 `served by another magpie`，`/v1/models` 一直 000
- systemd 没给 `HOME` → `magpie: HOME is not set`，服务起不来

---

## 转折点：换成 Docker 版 + 一个插件

关键提示来自朋友：**「用无头版 Docker 容器，带 WebUI，可以装反代插件，就能搞额度了。」**

### 第一步：推倒重来

```bash
systemctl disable --now magpie
rm -f /etc/systemd/system/magpie.service
rm -f /root/.local/bin/magpie
rm -rf /root/.config/magpie /root/.local/share/magpie
```

```bash
docker run -d --name magpie --restart unless-stopped \
  -p 127.0.0.1:3425:3425 -p 0.0.0.0:3430:3430 \
  -e MAGPIE_WEB_KEY=<16位以上> \
  -v magpie-config:/config \
  ghcr.io/yetone/magpie:latest web --addr 0.0.0.0:3430 --no-open
```

镜像 543MB，内存占用几乎可以忽略（整机可用 2.8G → 2.8G）。

### 第二步：插件才是正解

```bash
docker exec magpie magpie plugin add minimax
```

输出：

```
Downloading Bun 1.4.2, which plugins run on…
✓ added @magpie-community/opencode-minimax-auth@latest
  "minimax" is magpie's community plugin @magpie-community/opencode-minimax-auth
```

**这一条命令就是整件事的核心。** 插件负责 OAuth 登录并发出请求，
magpie 负责多账号、故障转移、用量统计——这才是"订阅转 API"的设计意图。

插件还顺手带了 20 个工具（出图、语音合成、视频生成、联网搜索）。

### 第三步：headless 登录（设备码）

服务器的容器里没有浏览器，`xdg-open` 不存在。但登录是**设备码流程**，正好适配：

```bash
docker exec -d magpie sh -c "magpie plugin login minimax-code > /tmp/login.log 2>&1"
docker exec magpie cat /tmp/login.log
```

```
https://account.minimax.cn/oauth-authorize?user_code=PZTV-ZP6T
Sign in to MiniMax Code in the browser and confirm the code PZTV-ZP6T; this finishes by itself.
```

**几个细节**（都踩过）：
- 登录 id 不是 `minimax`，是 **`minimax-code` / `minimax-code-global`**
- 必须 `docker exec -d`；用 `timeout` 会把进程杀掉，用户点了也白点
- **每次 login 都生成新 code，旧的立刻失效**——给用户的必须是最新那条
- 第一次给用户时，链接因为进程被杀作废了，用户白点了一次，第二次才成

成功后：

```
minimax-code (MiniMax Code, 6 models)  signed in as MiniMax073639
```

### 第四步：网关 key + 验证

```bash
docker exec magpie magpie gateway-key add bot
# sk-magpie-key-770990c7...
```

```
minimax-code/MiniMax-M3.1-Flash   M3.1-Flash
minimax-code/MiniMax-M3           M3
minimax-code/MiniMax-Image        MiniMax Image
minimax-code/MiniMax-H3           MiniMax H3
minimax-code/MiniMax-H3-Max       MiniMax H3 Max
minimax-code/MiniMax-Hailuo-2.3   MiniMax Hailuo 2.3
billing: plan     ← 走订阅额度，不额外扣钱
```

实测：

```bash
curl -X POST http://127.0.0.1:3425/v1/chat/completions \
  -H "Authorization: Bearer sk-magpie-key-..." \
  -d '{"model":"minimax-code/MiniMax-M3.1-Flash","messages":[...]}'
```

→ `"在直角三角形中，两条直角边的平方和等于斜边的平方。"`

**注意**：同一时刻 `GET /v1/models` 返回的是 `{"data":[]}`——空列表，但调用完全正常。
别被列表骗了。

---

## 接到网站：三处改动

```python
# 1. .env
MW_LLM_MAGPIE_BASE_URL=http://127.0.0.1:3425/v1
MW_LLM_MAGPIE_API_KEY=sk-magpie-key-...
MW_LLM_MAGPIE_MODEL=minimax-code/MiniMax-M3.1-Flash
MW_LLM_MAGPIE_VISION=1
MW_LLM_MAGPIE_NAME="备用1·MiniMax-M3.1"     # ← 带空格必须加引号

# 2. config.py：加字段 + ready 判定（三项齐全才算 ready）

# 3. llm.py 的 routes()：插在 primary 之后 = 备用第一名
```

最终线路（10 条）：

```
qwenmax → qwen38 → magpie → fallback → step → htmlkimi
        → htmlling → qwenfree → gemini2 → primary(末位)
```

实测：`[llm] 备用1·MiniMax-M3.1（minimax-code/MiniMax-M3.1-Flash）ok tokens=310`，1.9 秒。

---

## 三条可复用的结论

1. **订阅转 API 的唯一正道是「插件」**，不是抓 token、不是找隐藏接口。
   插件厂商已经把 OAuth、刷新、签名都封装好了。
2. **工具要装对形态**。同一个软件，二进制版和 Docker 版的能力可以差一个数量级
   （前者只认 API key，后者有完整插件系统）。装之前先看文档里有没有 "plugin" 章节。
3. **判断"能不能用"要发真实请求**，不要看 `/v1/models` 之类的元数据接口——
   它可能返回空但实际可用，也可能列一堆但全都不通。

---

## 附：这次踩过的所有坑

| 症状 | 根因 | 解法 |
|---|---|---|
| `direct_route_not_configured` | 拿 OAuth token 直连官方端点 | 走插件，别直连 |
| `MiniMax needs an API key` | 二进制版只支持 API key 型 | 换 Docker 版 |
| `served by another magpie`，models 一直 000 | `--addr` 和网关同端口 | Web 换 3430，网关留 3425 |
| `HOME is not set` | systemd 缺 HOME | `Environment=HOME=/root` |
| 登录一直 authorizing | 收回调的进程被杀 | `docker exec -d` 重跑 + 让用户点新链接 |
| pkill 后 SSH 断连 | `pgrep -f` 匹配到自己 shell | `pgrep -f "^/绝对路径"` |
| `M3.1: command not found` | .env 值含空格未加引号 | 加双引号 |
| 补丁 assert "count != 1" | 同段文本先插后删→两份 | 先删后插 |
