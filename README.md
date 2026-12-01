# 订阅额度 → OpenAI 兼容 API（magpie 插件路线）

把「只能在自己客户端里用的 AI 订阅套餐」变成「任何工具都能调的 API」。

这是 2026-12-01 一次真实实施的全过程：从踩坑（两次失败）到跑通（Docker + 插件），
包含所有报错、根因和解法。

## 一句话结论

> **用 magpie 的 Docker 版 + provider 插件走 OAuth。**
> 抓 token 直连官方端点会被服务端挡（`direct_route_not_configured`），
> 装二进制版也不认订阅登录态（只支持 API key 型）。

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
| [`references/case-study.md`](./references/case-study.md) | 完整实战复盘：两次失败 → 转折点 → 跑通，附全部报错对照 |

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

## 参考

- 官网：https://usemagpie.ai
- Docker 部署：https://usemagpie.ai/docs/docker
- 插件系统：https://usemagpie.ai/docs/plugins
- 源码：https://github.com/yetone/magpie

## License

MIT
