# 订阅额度 → OpenAI 兼容 API（magpie 插件路线）

把「只能在自己客户端里用的 AI 订阅套餐」变成「任何工具都能调的 API」。

两个真实实施案例，包含所有报错、根因和解法：

| 案例 | 难度 | 结果 |
|---|---|---|
| [MiniMax Code](./references/case-study.md) | 难（两次失败才跑通） | 6 个模型，含视频 Hailuo |
| [智谱 AutoClaw](./references/autoclaw-zhipu.md) | **易（8 分钟，零重试）** | **GLM-5.4 + 每天白送 500 积分** |

## 一句话结论

> **用 magpie 的 Docker 版 + provider 插件走 OAuth。**
> 抓 token 直连官方端点会被服务端挡（`direct_route_not_configured`），
> 装二进制版也不认订阅登录态（只支持 API key 型）。

## 最值得先看的一个：AutoClaw

如果你只是想知道「现在哪个最划算」，答案是[智谱 AutoClaw](./references/autoclaw-zhipu.md)：

```
模型      zai_glm-5.4 —— 1M 上下文 / 307K 输出 / 原生识图 / 工具调用
速度      文字 2.4s、识图 3.5s（比 Kimi-K3.1-Pro 快一倍多）
额度      每天签到 +500 积分，纯积分制无上限；日常问答走免费额度，不怎么扣
成本      插件 244 KB，未登录不加载；内存增量 ≈ 0
风险      低 —— 直连官方云 API，不是模拟客户端
登录      手机验证码，一条短信搞定（免浏览器）
```

## 快速开始

```bash
# 1. 部署（3425 网关给程序用，3430 WebUI 给浏览器用）
docker run -d --name magpie --restart unless-stopped \
  -p 127.0.0.1:3425:3425 \
  -p 0.0.0.0:3430:3430 \
  -e MAGPIE_WEB_KEY=<至少16位> \
  -v magpie-config:/config \
  ghcr.io/yetone/magpie:latest web --addr 0.0.0.0:3430 --no-open

# 2. 装插件（这一步是核心）
docker exec magpie magpie plugin add minimax

# 3. 设备码登录（headless 服务器可用）
docker exec -d magpie sh -c "magpie plugin login minimax-code > /tmp/login.log 2>&1"
docker exec magpie cat /tmp/login.log        # 拿链接给用户点

# 4. 生成调用网关的 key
docker exec magpie magpie gateway-key add bot

# 5. 验证（注意：别用 /v1/models 判断，直接发 chat）
curl -X POST http://127.0.0.1:3425/v1/chat/completions \
  -H "Authorization: Bearer sk-magpie-key-..." \
  -H "Content-Type: application/json" \
  -d '{"model":"minimax-code/MiniMax-M3.1-Flash",
       "messages":[{"role":"user","content":"你好"}],"max_tokens":50}'
```

跑通后的实际输出（走订阅额度，`billing: plan`，不额外计费）：

```
6 个模型：MiniMax-M3.1-Flash / MiniMax-M3 / MiniMax-Image
         / MiniMax-H3 / MiniMax-H3-Max / MiniMax-Hailuo-2.3
实测：1.9 秒返回，[llm] 备用1·MiniMax-M3.1 ok
```

## 仓库内容

| 文件 | 说明 |
|---|---|
| [`SKILL.md`](./SKILL.md) | 方法论：适用场景、六步流程、坑位清单、交付验证清单 |
| [`references/case-study.md`](./references/case-study.md) | 案例一：MiniMax Code 完整复盘——两次失败 → 转折点 → 跑通，附全部报错对照 |
| [`references/autoclaw-zhipu.md`](./references/autoclaw-zhipu.md) | 案例二：智谱 AutoClaw（GLM-5.4）——签到薅额度、headless 短信登录、cron 自动签到、接入下游两种形态 |

## 这次踩的核心坑（完整版见 SKILL.md）

| 症状 | 根因 |
|---|---|
| `direct_route_not_configured` | 拿 OAuth token 直连端点，服务端只认自家客户端签名 |
| `MiniMax needs an API key` | 装的是二进制版，它只支持 API key 型供应商 |
| 日志刷 `served by another magpie` | `--addr`（WebUI）和网关端口写成了同一个 |
| `HOME is not set` | systemd 服务缺 `Environment=HOME=/root` |
| 登录永远卡在 authorizing | 接收回调的进程被 `timeout` 杀了 |
| `/v1/models` 空列表但能调 | 元数据接口不可靠，判断可用性要发真实请求 |

## 适用范围

不限于 MiniMax。任何「靠 OAuth 登录、只给自家客户端用」的订阅制服务，
只要 magpie 社区有对应插件（命名规律 `@magpie-community/opencode-<name>-auth`），
流程完全一样。

**已实测可跑的（2026-12）**：

| 供应商 | provider id | 登录方式 | 备注 |
|---|---|---|---|
| MiniMax Code | `minimax-code` | 设备码 OAuth | 见案例一 |
| **智谱 AutoClaw** | `autoclaw` / `autoclaw-cn` | Google/z.ai OAuth / 手机短信 | **见案例二，最推荐** |
| Qoder（国际） | `qoder` | 设备码 | 17 模型，但与国内站账号独立 |
| Qoder（国内） | `qoder-cn` | 设备码 | 13 模型，含 Qwen4-Max / Kimi-K3.1-Pro |
| 讯飞 Loomy | `loomy` | 手机短信 / 粘 token | 每天 5000 积分，但识图不稳 |
| Trae | `trae-cn` / `trae-global` | **OAuth 回调** | headless 下登录会卡，只能走 WebUI |

**明确不推荐的两类**：

- **模拟桌面客户端**（如豆包工作）：只支持 macOS/Windows，Linux 服务器跑不了，且违反 ToS
- **订阅与客户端绑死**（如 Muse 个人智能体 vs Muse Code）：OAuth client 对不上，白折腾

## 参考

- 官网：https://usemagpie.ai
- Docker 部署：https://usemagpie.ai/docs/docker
- 插件系统：https://usemagpie.ai/docs/plugins
- 源码：https://github.com/yetone/magpie

## License

MIT
