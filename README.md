<div align="center">

# Muse 小火箭规则集

### 只代理 muse.ai 是不够的，Muse 还有 31 条域名在外面跑

**32 条域名 · 核心 4 域 + 全网复核扩展 + 鉴权全开**

[![Shadowrocket](https://img.shields.io/badge/Shadowrocket-RULE--SET-000000?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/jingcaifeng666-prog/muse-shadowrocket-rules)
[![Rules](https://img.shields.io/badge/Rules-32-blue?style=for-the-badge)](Muse.list)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Updated](https://img.shields.io/badge/Updated-2026--12--15-orange?style=for-the-badge)](Muse.list)

**直接复制导入（类型 RULE-SET，策略选美国节点，排在最上面）：**

```
https://raw.githubusercontent.com/jingcaifeng666-prog/muse-shadowrocket-rules/main/Muse.list
```

</div>

---

## 为什么一条 muse.ai 不够

很多人给 Muse 就写一条 `DOMAIN-SUFFIX,muse.ai,美国节点`，然后奇怪为什么语音打不开、附件传不上、虚拟机连不上。

因为 Muse 不止这一个域名。主站是一个，你的个人虚拟机是 `metaaivm.com`，分享内容和附件在 `metaaiusercontent.com`，后端在 `meta.ai`，还有实时语音、语音听写、播客 CDN、OHTTP 中继，各走各的域名。漏掉哪个，哪个就走错节点，地区判断就翻脸。

另一个极端是把 `meta.com`、`facebook.com`、`instagram.com` 整域全拉走美国。Muse 是稳了，Instagram 和 Facebook 也跟着绕远路，这叫连坐，没必要。

这个仓库的做法是把整理到的 32 条域名一条一条列出来，钉在美国节点上。2026-12-15 起鉴权那 7 条也全开了，Quest、Instagram 登录跟着走美国节点，换来的是 Muse 登录、重登不再抽风。

---

## 这是什么

一份 Shadowrocket（小火箭）的 `RULE-SET` 规则集，只管 Muse 的流量。32 条全开，核心 4 域来自专门给 Muse 做的规则仓库，其余是 2026-12-15 全网复核逐条核对补上的，鉴权 7 条、Meta AI / Llama 3 条、社区出现过的 2 条也都在里面。一条链接导入。仍然不碰 `meta.com`、`facebook.com`、`instagram.com` 整域。

适合 iPhone 用小火箭、用 Muse 又需要固定走美国节点的人，实时语音通话目前只放开美国和加拿大。账号资格、订阅、地区开通这些事规则解决不了。

---

## 快速开始（1 分钟）

**第 1 步：复制规则集链接**

```
https://raw.githubusercontent.com/jingcaifeng666-prog/muse-shadowrocket-rules/main/Muse.list
```

**第 2 步：在小火箭里添加**

打开 Shadowrocket → 配置 → 点你正在用的配置 → 规则 → 右上角 `+`：

| 设置项 | 填什么 |
| --- | --- |
| 类型 | `RULE-SET` |
| 策略 | 你的美国节点，或走美国节点的 AI 组 |
| 规则集 | 粘贴上面那条链接 |

**第 3 步：把这条规则拖到通用 AI / Facebook / Global 规则上面**

规则从上往下匹配，先命中先算。放下面会被通用规则先截走，等于白加。靠上放，`FINAL` 前面。

**第 4 步：保存，打开 Muse 试一次**

能正常聊天、虚拟机连得上，就成了。

---

## 32 条域名，每条是干嘛的

### 核心 4 域：Muse 的命门

| 域名 | 作用 |
| --- | --- |
| `muse.ai`（后缀） | 主站和 App 接口，登录、会话都在这上面，含 `platform.muse.ai` |
| `metaaivm.com`（后缀） | 你的个人虚拟机网关，App 通过 `wss://hatch.metaaivm.com` 连你的专属虚拟机，文件也走这里 |
| `metaaiusercontent.com`（后缀） | 分享出去的对话内容、附件存在这个域名下 |
| `meta.ai`（后缀） | Meta AI 后端，含 `agent.meta.ai`、`hatch-api.meta.ai`、`dev.meta.ai` |

这 4 条来自专门给 Muse 做的规则仓库，是整份规则的地基。只加这 4 条，日常聊天基本够；下面 16 条是把边边角角补严实。

### 扩展 8 条：产物、中继、想象

| 域名 | 作用 |
| --- | --- |
| `museai.com`（后缀） | Muse 的生产环境域名 |
| `ecto1.ai`（后缀） | Hatch 的 Ecto1 服务，含播客 CDN `hatch.ecto1.ai` |
| `ecto1usercontent.com`（后缀） | Ecto1 的用户内容 |
| `meta-agents-apps.workers.dev`（后缀） | Meta Agents 应用 |
| `production.museai.com` | Muse 生产接口 |
| `meta-ohttp-config-prod.fastly-edge.com` | OHTTP 中继配置 |
| `meta-ohttp-relay-prod.fastly-edge.com` | OHTTP 中继 |
| `imagine.meta.com` | Imagine 图像生成 |

### 2026-12-15 新增 8 条：全网复核补的漏

| 域名 | 作用 |
| --- | --- |
| `hatch.club`（后缀） | Muse 扩展权限里出现的域名，之前没人收录 |
| `node.hatch.one` | Hatch 节点，Synlence 最新 AI 表收录 |
| `genai-hatch-realtime.facebook.com` | 实时语音，名字里就带 hatch |
| `meta-ai-realtime.facebook.com` | Meta AI 实时通道 |
| `shortwave.facebook.com` | 语音听写 ASR 端点，你对它说话，它走这里 |
| `ar-genai.graph.meta.com` | GenAI 的 Graph 接口 |
| `ai.meta.com`（后缀） | 在 meta.com 下面，`meta.ai` 后缀盖不住，必须单独列 |
| `aidemos.meta.com`（后缀） | 同上，AI 演示相关 |

---

## 鉴权和 Meta AI 那 12 条，现在也全开了

**鉴权 7 条：**
`auth.meta.com`、`accountscenter.meta.com`、`meta.graph.meta.com`、`ar.graph.meta.com`、`graph.facebook.com`、`b-graph.facebook.com`、`www.facebook.com`

这 7 条以前是注释掉的，怕连坐 Quest / Instagram 登录。2026-12-15 起全开，代价是 Quest、Instagram、Facebook 登录也跟着走美国节点，好处是 Muse 登录、Token 过期重登不会再因为鉴权走错地区而失败。你要是介意连坐，把这 7 条行首加回 `#` 就行，下面有现成的关法。

**Meta AI / Llama 3 条：**
`llama.com`、`llamameta.net`、`atmeta.com`，是 Meta AI 的，不是 Muse 本体的，一并开了。

**社区出现过的 2 条：**
`ep7.facebook.com` 和关键词 `muse-spark`，作用没完全查实，也一并开了，先用着看。

**千万不要加的：**
`meta.com`、`facebook.com`、`facebook.net`、`fb.com`、`fbcdn.net`、`instagram.com` 整域。网上有攻略让你全加，那是把 Instagram、Quest、Facebook 一起绑架走美国节点，Muse 稳了，日常全废了。这个仓库的每一条都是具体主机名或窄后缀，就是为了不连坐。

---

## 需要注意的 12 条：默认全开，不想要可以自己关

默认给你的文件是 32 条全开的。下面这 12 条是需要你知道的，关不关你自己定，关掉不影响 Muse 日常聊天，只影响登录和 Meta AI 那部分。

| 这几条 | 开着会怎样 | 关掉会怎样 |
| --- | --- | --- |
| 鉴权 7 条：`auth.meta.com`、`accountscenter.meta.com`、`meta.graph.meta.com`、`ar.graph.meta.com`、`graph.facebook.com`、`b-graph.facebook.com`、`www.facebook.com` | Muse 登录、重登走美国节点，更稳；代价是 Quest、Instagram、Facebook 登录也跟着走美国 | 登录流量回到你原来的分流，Muse 登录或 Token 过期重登时可能失败 |
| Meta AI / Llama 3 条：`llama.com`、`llamameta.net`、`atmeta.com` | Meta AI、Llama 相关流量走美国节点 | 这部分回到原来的分流，跟 Muse 本体无关 |
| 社区 2 条：`ep7.facebook.com`、关键词 `muse-spark` | 作用没完全查实，先开着兜底 | 少一个兜底，日常基本没感觉 |

**怎么关：** 不要直接改远程链接里的文件，你改不了。把 `Muse.list` 下载下来，在小火箭里改成本地规则，或者复制一份到你自己的配置里，然后在不想用的那几条行首加一个 `#`，比如：

```
#DOMAIN,auth.meta.com
#DOMAIN,www.facebook.com
```

加了 `#` 的行小火箭会跳过，等于关掉。想再打开，把 `#` 去掉就行。其余 20 条是 Muse 本体的，别关，关了语音、附件、虚拟机就可能漏网。

## 常见问题

**Q1：加了 Muse 还是走错节点，怎么办？**
先查三件事：这条规则在不在、策略是不是美国节点、顺序是不是在通用 AI 规则上面。再确认美国节点组里有节点、延迟能通。都对了还不对，看小火箭「数据」页的最近连接，找 Muse 实际连的域名有没有漏网的，补进来。

**Q2：语音通话还是打不开？**
实时语音的媒体流可能还走另外的 Meta 媒体服务器，公开资料里没列全。这份规则已经把能查到的实时、听写端点都收进来了；还不行，下一步是看连接记录里 Muse 实际连了哪些域名，再补，不要凭空猜。也要确认账号本身的语音功能是开通的——规则解决不了账号资格。

**Q3：登录不上 / Token 过期重登失败？**
鉴权 7 条已经全开了，先查顺序和节点。不要把 `facebook.com` 整域加上。

**Q4：为什么不直接把 Meta 全家桶都走美国？**
因为连坐。你的 Instagram、Quest、Facebook 不需要走美国，硬拉过去只会慢、还可能触发风控。精准分流的意义就是：该走的走，不该走的不动。

**Q5：这条规则要放哪？**
通用 AI、Facebook、Global 规则上面，`FINAL` 前面。放下面等于白加。

---

## 来源

2026-12-15 全网复核，逐个抓取原文核对：

- 核心 4 域 + 鉴权 7 域：[qq2292228620-svg/Muse.Loon.rule](https://github.com/qq2292228620-svg/Muse.Loon.rule) 的 Muse.list / Muse_WithAuth.list
- 扩展：[rules.aapls.com 的 Ai.list](https://rules.aapls.com/RuleSet/Ai.list)（Meta / Muse AI 节）
- 新增：[SynlenceLab/SynlenceRule 的 AI.list](https://github.com/SynlenceLab/SynlenceRule)（2026-12-15 版）、[nullgen-inc/ai-blocklist](https://github.com/nullgen-inc/ai-blocklist) 的 Muse 域名表、Muse Chrome 扩展 host 权限、社区逆向分析的端点表

感谢以上上游作者。规则本身是公开信息的整理，版权归各自原作者所有。

---

## 更新日志

| 日期 | 改动 |
| --- | --- |
| 2026-12-15 | 首版发布：20 条（核心 4 + 扩展 8 + 全网复核新增 8），鉴权 7 条注释保留 |
| 2026-12-15 | 32 条全开：鉴权 7 条、Meta AI / Llama 3 条、社区 2 条全部启用 |

---

## 免责声明

本仓库只整理公开的域名分流规则，不提供节点、不提供订阅、不保证任何地区可用性。使用后果自负，请遵守当地法律法规和相关服务条款。

## 许可

[MIT](LICENSE)
</div>
