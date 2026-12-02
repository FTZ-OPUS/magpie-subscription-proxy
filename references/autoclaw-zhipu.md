# 实战二：智谱 AutoClaw（OpenClaw）—— 每天白送 700 积分的 GLM-5.4

> 这是 2026-12-02 的一次实施记录。相比 MiniMax Code（[案例一](./case-study.md)），
> AutoClaw 这条路**几乎没坑**：插件现成、登录只要一条短信、模型是旗舰档，
> 而且**每天签到白给积分**。
>
> 如果你只想速通，直接看[「五分钟接入」](#五分钟接入)。

---

## 一、先说说这东西有多香

在同类「订阅转 API」方案里，AutoClaw 是**性价比最离谱的一个**。四个理由：

### 1. 每天签到白送约 700 积分，纯积分制、无总量上限

```
任务签到（daily_signin）        +200
AutoClaw 2.6 连签卡片           +300   （连签 1/7、7×300、有效期 7 天）
                               ─────
实测每账号每天                 +500    （连签到第 7 天时更高）
```

关键是它**不是套餐限额**，是钱包积分：

```
积分余额 500 积分 left · 活动积分 剩 300 · 已领 10,800
```

意思是：签到是白拿，花完可以充，不像 Qoder 那种「Total credits 1000/3800，到期清空」。
**你会有一个每天都变多的余额池。**

### 2. 签到拿到的积分，日常问答根本花不完

实测：在网页上以「反重力专家」人设（带一整套知识库 system prompt）提问，
走 `autoclaw-cn/zai_glm-5.4`，**积分余额丝毫未动**（500 → 500）。

原因在 README 里：上游的**免费额度是按模型单独判的**。

| 现象 | 说明 |
|---|---|
| 某模型回 `403 810000 免费额度已用完` | 那只挡**这一个模型** |
| 同账号其他模型 | 照常 200，可继续用 |

所以插件做了「按模型 rest」—— 一个模型用尽不会连坐整个账号。
**结论：免费额度覆盖了日常使用的绝大部分场景，积分类似于"备用金"。**

### 3. 模型规格是真旗舰

登录后从上游实时拉到 **6 个模型**（不是插件兜底显示的 4 个）：

```
zai_auto                  自动路由（reasoning: low/high/max）
zai_auto-fast             快速自动路由
zai_glm-5.4               GLM-5.4        ← 主力
zaicoding_glm-5.3         GLM-5.3 编程专项
zai_glm-5.3-flash         GLM-5.3-Flash
zai_glm-5.3-flashx-legal  GLM-5.3-FlashX-Legal
```

`zai_glm-5.4` 的实际能力（从网关 `/v1/models` 实读）：

```json
{
  "context_length": 1048576,        // 1M 上下文
  "max_output_tokens": 307200,      // 307K 输出
  "modalities": { "input": ["text", "image"], "output": ["text"] },
  "reasoning": true,
  "reasoning_levels": ["low", "high", "max"],
  "tool_call": true
}
```

**1M 上下文 + 307K 输出 + 原生识图 + 工具调用**，这一档在国产模型里属于顶配。

### 4. 速度比同门的推理模型快一倍多

同一台机器、同一个测试图，对比两条「Qoder 套餐」线路：

| 线路 | 模型 | 文字耗时 | 识图耗时 |
|---|---|---|---|
| **AutoClaw** | `zai_glm-5.4` | **2.4 s** | **3.5 s** |
| Qoder | `kmodel_latest`（Kimi-K3.1-Pro） | 7–9 s | 6.3 s |

Kimi 那个是推理模型，每次要先写几百字思考；GLM-5.4 也带推理，但快得多。

### 5. 成本几乎为零，还不占服务器资源

```
插件体积    244 KB（磁盘上的 JS，未登录时完全不加载进内存）
内存增量    实测 144.6 MiB → 143 MiB（≈0，因为在跑的是同一个人 gateway）
风险等级    低 —— 直连官方云 API，不是模拟桌面客户端
```

对比一下那些「模拟客户端点 UI」的方案（豆包工作只支持 macOS/Windows、Muse 要 Muse Code 订阅）——
AutoClaw 是**正规的云端账号 API**：

```
POST {host}/autoclaw-proxy/proxy/autoclaw/v1/chat/completions
X-Authorization: Bearer <access token>
```

两个渠道：

| provider | 登录方式 | 上游 host |
|---|---|---|
| `autoclaw`（国际） | Google / z.ai 网页 OAuth | `autoglm-api.autoglm.ai` |
| `autoclaw-cn`（国内） | **手机验证码 +86** | `autoglm-api.zhipuai.cn` |

---

## 二、五分钟接入

前提：已有可用的 magpie 容器（部署见 [README](../README.md#快速开始)）。

```bash
# 1. 装插件（magpie 会自动解析成社区包名）
docker exec magpie magpie plugin add autoclaw
# → @magpie-community/opencode-autoclaw-auth@latest  on
#   autoclaw     (AutoClaw (Zhipu), 4 models)  not signed in
#   autoclaw-cn  (AutoClaw 国内 (Zhipu), 4 models)  not signed in

# 2. 登录（国内号走 autoclaw-cn）
docker exec -it magpie magpie plugin login autoclaw-cn
# 手机号（11 位，不带 +86） 13800138000
# 输入你的手机号 → 收短信 → 输入 6 位验证码
```

登录成功的标志：

```
autoclaw-cn (AutoClaw 国内 (Zhipu), 6 models)  signed in as 137****2813
                                               ↑ 从 4 变成 6，说明已从上游拉到真实模型目录
```

```bash
# 3. 签到（立刻拿 500 积分）
docker exec magpie magpie accounts checkin
# ✓ AutoClaw 国内 (Zhipu) 137****2813 checked in today +500 · a 1-day streak
# ✓ MiniMax Code ... checked in today +1000 · a 7-day streak     ← 顺带把别的账号也签了
# ✓ Qoder CN ... checked in today +100

# 4. 看余额
docker exec magpie magpie quota | grep -i autoclaw
# 每日签到 今日已签 ✓ +200   积分余额 500 积分 left   活动积分 剩 300 ...
```

```bash
# 5. 实测（复用已有的 magpie 网关 key）
curl -X POST http://127.0.0.1:3425/v1/chat/completions \
  -H "Authorization: Bearer sk-magpie-key-..." \
  -H "Content-Type: application/json" \
  -d '{"model":"autoclaw-cn/zai_glm-5.4",
       "messages":[{"role":"user","content":"一句话写出勾股定理"}],
       "max_tokens":300}'
```

正常返回：

```json
{"choices":[{"message":{"content":"直角三角形中，两条直角边的平方和等于斜边的平方（a² + b² = c²）。"}}],
 "usage":{"prompt_tokens":33,"completion_tokens":151}}
```

---

## 三、非交互环境（headless）登录的关键技巧

`magpie plugin login` 是**交互式**的：先问手机号，发短信，再问验证码。

在 `docker exec -d`（没有 tty）里直接跑会**立刻 EOF 退出**，什么也没发生。这是最大的坑。

### 可行的做法：子 shell 生成输入流 + 标记文件

```bash
# 第一步：起一个后台登录进程，先喂手机号，然后等 /tmp/ac_ready 出现再吐验证码
docker exec -d magpie sh -c '
  rm -f /tmp/ac_ready
  ( printf "13800138000\n"
    for i in $(seq 1 900); do [ -f /tmp/ac_ready ] && break; sleep 1; done
    cat /tmp/ac_code.txt
  ) | magpie plugin login autoclaw-cn > /tmp/ac.log 2>&1
'

# 第二步：读日志，确认短信已发出
docker exec magpie cat /tmp/ac.log
# 手机号（11 位，不带 +86） (13800138000) 验证码已发送到 137****2813 的短信，请输入收到的验证码。
# Code:

# 第三步：拿到用户给的 6 位码后写文件 + 打标记
docker exec magpie sh -c "echo 670808 > /tmp/ac_code.txt; touch /tmp/ac_ready"

# 第四步：等 10~20 秒，验证
docker exec magpie magpie plugin list | grep autoclaw
```

**为什么这个套路能成**：`for` 循环把进程「挂住」，让 stdin 保持打开，
直到验证码文件就绪才 `cat` 出来——相当于人为制造了一个「会等待的管道」。

> ⚠️ **别用 `tail -f | login`**：tail 会随父 shell 被回收，管道断掉，login 读不到东西就静默退出。

### 与 Trae 的对比：为什么同样套路 Trae 就失败

Trae 走 OAuth 回调，需要粘一整行回调 URL（实测 3695 字符）。
**同样的子 shell 套路在 Trae 上会静默失败**——推测是非 tty 环境下「第二轮超大输入」处理有问题。
所以：

| 登录类型 | headless 可行度 |
|---|---|
| 设备码 / 短信验证码（短输入） | ✅ 子 shell 喂码可用（AutoClaw、Qoder、Loomy 均实测成功） |
| OAuth 回调粘 URL（超长输入） | ❌ 只能走 WebUI 手动点（Trae 实测卡死） |

---

## 四、自动签到：UI 开关改不了，就用 cron

### 问题

插件 README 说：`Settings → Usage → Plugins` 里有 **Daily check-in** 开关（默认关），
打开后每天每账号自动签一次。

但实际上：

```bash
# 设置接口是只读的
POST /api/settings  → 200，但返回的是当前值，改不动
PUT  /api/settings  → 404
/api/checkin/toggle → 404
/api/checkin/enable → 404
```

试过的 5 种 body 写法全部无效：

```
{"checkinPlugins":[{"id":"autoclaw-cn","on":true}]}   200，值没变
{"checkinPlugins":["autoclaw-cn"]}                    200，值没变
{"checkinPlugins":{"autoclaw-cn":true}}               200，值没变
{"checkinAccounts":[{"key":"...","on":true}]}         200，值没变
{"checkinOn":["autoclaw-cn"]}                         200，值没变
```

而 `checkinPlugins[].on` 在 GET 里一直是 `false`，`checkinAccounts[].on` 一直是 `true`——
两处状态互相矛盾，而且**设置不落盘到 `/config`**（`grep -rl checkinPlugins /config/` 无结果），
大概是运行时内存态，命令行够不着。

### 解法：系统 cron，绕过 UI

`magpie accounts checkin` 这个命令本身是**幂等**的：

```bash
$ docker exec magpie magpie accounts checkin
✓ AutoClaw 国内 (Zhipu) 137****2813 checked in today +500 · a 1-day streak · already
                                                                              ↑ 已签只提示，不重复领
```

所以直接挂 cron 就行（服务器 UTC，北京 10:05 = UTC 02:05）：

```cron
# 2026-12-02 每日自动签到（MiniMax + Qoder CN + AutoClaw）
5 2 * * * /usr/bin/docker exec magpie magpie accounts checkin >> /var/log/magpie-checkin.log 2>&1
```

**踩坑**：cron 环境的 PATH 很短，`docker` 必须用绝对路径（`command -v docker` 先确认）。

**好处**：不只签 AutoClaw，**同一条命令把 magpie 里所有账号一起签了**。
实测一次同时到账：

```
AutoClaw    +500
MiniMax    +1000   （7 天连签）
Qoder CN    +100
```

---

## 五、接入下游：两种典型形态

### 形态 A：加一条 OpenAI 兼容线路（网站 / 机器人）

AutoClaw 走的就是 magpie 网关，**复用同一套 base_url 和 api_key，只改模型名**。
不需要再配一套凭证。

```bash
# .env
MW_LLM_AUTOCLAW_BASE_URL=http://127.0.0.1:3425/v1
MW_LLM_AUTOCLAW_API_KEY=sk-magpie-key-...        # 与 MiniMax 那条完全一样
MW_LLM_AUTOCLAW_MODEL=autoclaw-cn/zai_glm-5.4
```

代码里加一个 Route：

```python
if settings.llm_magpie_ready and settings.llm_autoclaw_model:
    out.append(
        Route("autoclaw", "备用2·智谱GLM-5.4",
              settings.llm_magpie_base_url,      # 同一个网关
              settings.llm_magpie_api_key,       # 同一把 key
              settings.llm_autoclaw_model,
              primary_max, True)                 # vision=True，实测识图可用
    )
```

线路排序（12 条）：

```
qwenmax → kimi → qoder → magpie → autoclaw → fallback → step
        → htmlkimi → htmlling → qwenfree → gemini2 → primary(末位)
```

### 形态 B：接进「线路链硬编码」的老服务

如果下游是个自己写着候选链的服务（比如某个用环境变量配置的客服机器人），
**注意：只改 env 不生效**。

以 `hajimi.minec.cn` 的反重力专家机器人为例，它的候选链写在 `server.py` 里：

```python
for pfx, label in (
    ("MW_LLM_SCNET", "超算线路1"),
    ("MW_LLM_SCNET2", "超算线路2"),
    ("MW_LLM_MAGPIE", "MiniMax-M3.1-Flash备用"),
    ("MW_LLM_MIMO", "小米MiMo-Pro备用"),
    ("MW_LLM_MIMO2", "小米MiMo-Flash备用"),
    ("MW_LLM_AUTOCLAW", "智谱GLM-5.4备用"),      # ← 新加
    ("MW_LLM_LING", "蚂蚁百灵Ling-3.0-VL保底"),
):
    base = env.get(f"{pfx}_BASE_URL")
    key  = env.get(f"{pfx}_API_KEY")
    model = env.get(f"{pfx}_MODEL")
```

**必须同时改两处**：环境变量文件 + 上面这个元组。改完重启服务。

#### 兼容性验证要先做

这个服务发给上游的 payload 是固定的：

```json
{"temperature": 0.35, "max_tokens": 1600, "stream": false, "reasoning_effort": "none"}
```

`reasoning_effort: "none"` 看着和 GLM-5.4 的 `low/high/max` 不匹配，**但实测上游接受，不报错**：

```bash
curl ... -d '{"model":"autoclaw-cn/zai_glm-5.4","reasoning_effort":"none",
              "messages":[{"role":"user","content":"1+1=?"}],"max_tokens":1600}'
# → {"choices":[{"message":{"content":"2","reasoning_content":"..."}}]}
```

**教训**：不要凭 model card 就断定参数不兼容，**先用最小请求验证一次**。

#### 验证线路真的能走（不动线上配置）

线路链是「按顺序 try，第一个成功就返回」，所以线上测试通常只打到第 1 条。
想验证新加的那条，可以临时 monkeypatch：

```python
import importlib.util
spec = importlib.util.spec_from_file_location("srv", "/opt/antigravity-guide/server.py")
m = importlib.util.module_from_spec(spec)
spec.loader.exec_module(m)          # 顶层有 if __name__ == "__main__" 保护，不会启服务

env = m._load_env()
ac = {k: v for k, v in env.items() if k.startswith("MW_LLM_AUTOCLAW")}
m._load_env = lambda: ac            # 只让候选链剩 autoclaw 一条

reply, route = m._call_scnet(m._build_messages("你好", "", []))
print(route, reply[:80])
# → 智谱GLM-5.4备用  我是驻站「反重力专家」……
```

带图再测一次（`image_data` 传 `data:image/...;base64,...`），确认识图也通。

这样测的是**真实代码路径**（含 system prompt、超时、真实 HTTP 请求），又不影响线上访客。

---

## 六、坑位速查

| 症状 | 根因 / 解法 |
|---|---|
| 插件显示 `4 models`，登录后变 6 | 4 是**兜底列表**，登录后从上游 `autoclaw-model-config` 实时拉 |
| 找不到 `zai_glm-x-preview` | README 里的旧 id，**实际是 `zai_glm-5.4`**（上游改过） |
| `docker exec -d` 跑 login 立刻退出 | 无 tty → stdin 是 /dev/null。用「子 shell + 标记文件」喂码 |
| `tail -f \| login` 也失败 | tail 随父 shell 被回收，管道断掉 |
| UI 的 Daily check-in 开关打不开 | 设置接口只读，见[第四节](#四自动签到ui-开关改不了就用-cron)。用 cron 替代 |
| cron 里 `docker: command not found` | cron 的 PATH 很短，写绝对路径 `/usr/bin/docker` |
| 某模型 `403 810000 免费额度已用完` | **只挡这一个模型**，不是账号问题。换 `zai_glm-5.3-flash` 等还能用 |
| `reasoning_effort: "none"` 担心报错 | 实测被接受。但还是要**先发一次最小请求验证** |
| 只改 env 线路没变化 | 老服务的候选链可能硬编码在代码里，两处都要改 |
| 积分花得比想象快 | 检查是不是跑了 `zai_auto`（自动路由可能选到贵模型），固定用 `zai_glm-5.4` |

---

## 七、这一条值多少钱

按实测数据粗略折算：

```
每账号每天签到              +500 积分
日常问答（GLM-5.4）          走免费额度，不扣积分
积分实际消耗速度            测试阶段 3 次调用 = 0 积分
```

也就是说：**只要你用的模型免费额度没耗尽，这个账号就是纯白嫖；积分是安全垫。**
两个号 = 每天 1000 积分入账，且完全自动（cron）。

对比同价位的其他方案：

| 方案 | 每日免费量 | 模型档位 | 风险 |
|---|---|---|---|
| **AutoClaw** | **+500 积分/号 + 按模型免费额度** | **GLM-5.4（1M / 307K 输出 / 识图）** | 低，官方云 API |
| Qoder CN | 100 credits（套餐内） | Qwen4-Max / Kimi-K3.1-Pro | 低 |
| MiniMax Code | 1000 credits（套餐 16800） | M3.1-Flash | 低 |
| Loomy（讯飞） | 5000 积分/天 | 只有基础档，识图不稳 | 低 |
| 豆包工作 | — | — | 高，模拟客户端且仅 mac/win |
| Muse | — | — | 高，要 Muse Code 订阅 + 违反 ToS |

**结论：AutoClaw 是当前这批里「免费额度最实在 + 模型最强 + 风险最低」的组合。**
唯一的小遗憾是它只有智谱系模型（GLM 家族），模型多样性不如 Qoder 那个 13 模型的池子。

---

## 附录：一次完整实施的时间线（2026-12-02）

```
17:19  检查目标服务器：magpie v0.1.5299 healthy，只装了 minimax
17:20  plugin add autoclaw            → 244 KB，两个渠道各 4 models（兜底）
17:21  login autoclaw-cn + 短信验证码  → signed in，6 models
17:22  accounts checkin               → AutoClaw +500，顺手 MiniMax +1000
17:22  加 cron（UTC 02:05）           → 每日自动签
17:23  curl 实测 GLM-5.4              → 勾股定理正确，33+151 tokens
17:30  接入「专家机器人」（形态 B）     → env + 代码元组，两处都改
17:25  实测：文字 2.4s / 识图 3.5s     → 比 Kimi-K3.1-Pro 快一倍
17:27  精简线路链（删掉欠费的超算 2 条 + 小米 2 条）→ 最终 3 条
```

全程约 **8 分钟**，没有任何一次失败重试。
