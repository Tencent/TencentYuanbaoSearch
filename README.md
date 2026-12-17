# 元宝搜索skill

> **开源协议**：Apache-2.0，见 [LICENSE](LICENSE)；第三方归属与商标声明见 [NOTICE](NOTICE) / [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)。
> **开源范围**：本仓库仅包含客户端 Skill 文档与脚本。后端「腾讯云元宝搜索 WSA」为商业 API 服务，不在开源授权范围内，使用者需自行申请 API Key 并遵守腾讯云服务条款。
> **二次开发**：允许在遵守 Apache-2.0（保留版权声明、LICENSE、NOTICE，并显著标注修改）的前提下二次开发与独立发布；不得以「腾讯」「元宝」「腾讯云」等商标为衍生版本背书或暗示官方认证。
> **商标**：文中涉及的第三方产品与模型名称归各自权利人所有，仅作指代，不代表官方合作或认证。

元宝搜索skill以互联网全网公开资源为基础，叠加腾讯优质内容生态，结合元宝APP联网搜索应用实践，从数据收录到智能检索召回，全链路构建AI友好搜索引擎。

针对用户对话中的关键问题（query）实时搜索互联网内容，返回最新相关的、高质量网页的内容信息，包括文章标题、摘要、url地址、发布时间、发布站点等，为大模型提供关键有效的决策信息，为用户提供更精准、更高质量的回答。

## 使用场景
通过接入元宝搜索skill，为大模型拓展互联网信息实时检索能力，突破大模型知识困局，帮助大模型准确理解并快速回应用户的多样化问题。
- **信息查询**：搜索特定主题的互联网信息
- **热点追踪**：获取最新的新闻、资讯
- **知识检索**：查找百科、教程等知识类内容

## 工具特性
- **信息自动去噪，token消耗更友好**
- **毫秒级响应结果**
- **百亿索引内容库**
- **支持指定网址检索**
- **支持指定时间范围检索**
- **独家插件内容来源，如天气、股价、汇率等**

## 项目结构

```
searchapi_skill/                      # 仓库根
├── LICENSE / NOTICE / THIRD_PARTY_LICENSES.md
├── README.md                         # 本文件（项目说明 + 使用文档 + 评测复现）
├── tencent-yuanbao-search/           # Skill 本体（可独立分发）
│   ├── SKILL.md                      # 给 Agent / 模型读的技能定义（触发时机、参数、工作流）
│   ├── scripts/websearch.py          # 搜索执行脚本
│   └── references/setup.md           # 各 Agent 安装与 API Key 配置详细指南
└── tencent-yuanbao-search-mcp/       # MCP 接入方式
    └── README.md                     # MCP 服务地址、客户端配置、工具说明
```

> 除 Skill 外，元宝搜索也提供 **MCP 服务**，支持 MCP 的 Agent / 客户端配置远程地址即可接入，无需本地运行环境，详见 [`tencent-yuanbao-search-mcp/README.md`](tencent-yuanbao-search-mcp/README.md)。

## 安装与配置

### 1. 安装 Skill

将整个 `tencent-yuanbao-search/` 目录放入您所用 Agent 的技能目录（如通用目录 `.agents/skills/`
或 `~/.agents/skills/`）；或在支持 Agent Skills 的 Agent 中直接说"帮我安装这个 skill：[https://github.com/Tencent/TencentYuanbaoSearch.git](https://github.com/Tencent/TencentYuanbaoSearch.git)。

各 Agent 的具体目录、参数与注意事项详见 [`tencent-yuanbao-search/references/setup.md`](tencent-yuanbao-search/references/setup.md)。

### 2. 获取并配置 API Key

本 Skill 需要腾讯云元宝搜索的服务 API Key：

- **[开通服务](https://console.cloud.tencent.com/wsapi/index?tab=apikey)**：登录腾讯云元宝搜索控制台，开通服务。（元宝搜索服务有多个版本，使用时将根据您开通的实际版本提供相应服务，不同版本间的功能差异请参照[产品文档](https://cloud.tencent.com/document/product/1806/121794)）
- **[创建 API Key](https://console.cloud.tencent.com/wsapi/index?tab=apikey)**：创建服务 API Key 并保存。
- **[免费额度](https://console.cloud.tencent.com/wsapi/activity)**：登录腾讯云元宝搜索-活动专区页面，查看免费额度发放规则，具体规则以页面信息为准。

将 API Key 配置为环境变量 `TENCENTCLOUD_WSA_APIKEY`，Skill 会自动读取。最通用的方式（适用于所有 Agent）：

```bash
# macOS / Linux：写入 shell 配置文件后重启 Agent
echo 'export TENCENTCLOUD_WSA_APIKEY="sk-xxxxxxxx"' >> ~/.zshrc
source ~/.zshrc
```

各 Agent 的专属配置入口（如 OpenClaw 的 `.env`、Claude Code 的 `settings.json` 等）详见
[`tencent-yuanbao-search/references/setup.md`](tencent-yuanbao-search/references/setup.md)。

### 3. 运行环境

需 **Python ≥ 3.7**（脚本使用了 `@dataclass`），无需安装第三方依赖（仅用标准库）。

### 4. 验证

```bash
cd tencent-yuanbao-search
python3 scripts/websearch.py --query="测试"
```

能返回 `## 查询词:测试, 搜索结果:N条` 即表示配置成功。

## 使用示例
**用户输入：**
```
帮我搜索一下 北京故宫
```

**输出示例：**  
输出结果为markdown格式，方便大模型读取
``` 
## 查询词:北京故宫, 搜索结果:8条
...
1. [故宫博物院](http://keywords.china.org.cn/m/2025-07/02/content_117958812.html)
    - 摘要: 故宫博物院成立于1925年,是在明清皇宫紫禁城及其收藏基础上建立起来的大型综合性博物馆。故宫博物院拥有两大文化资源,一是紫禁城宫殿建筑,二是186万余件/套藏品...
    - 内容发布时间: 2025/07/02 00:00:00
    - 网站: 中国网
    - 相关性得分: 0.954
    - 相关图片: [北京故宫博物院全景](https://images.china.cn/site1007/2025-07/02/117958812_6574cfb2-20f5-400d-8c33-5731bebbb8c6copy.png.2)
...
```

## 输入输出字段说明

搜索通过 `tencent-yuanbao-search/scripts/websearch.py` 执行，命令行参数会映射为底层接口（`POST /SearchPro`）的请求字段；返回结果由脚本统一渲染为 Markdown 文本输出。

### 接口信息

| 项 | 值 |
|---|---|
| 请求地址 | `POST https://api.wsa.cloud.tencent.com/SearchPro` |
| 鉴权 | 请求头 `Authorization: Bearer <API Key>`，API Key 从环境变量 `TENCENTCLOUD_WSA_APIKEY` 读取 |
| 官方文档 | [元宝搜索 API 文档](https://cloud.tencent.com/document/api/1806/121811) |

### 输入字段

| 命令行参数 | 接口字段 | 类型 | 必填 | 取值 / 格式 | 默认 | 说明 |
|---|---|---|---|---|---|---|
| `--query` | `Query` | String | 是 | 任意搜索词，如 `今天北京的天气` | — | 搜索关键词；UTF-8 字节数建议不超过 1500（约 500 个中英文字符） |
| `--site` | `Site` | String | 否 | 指定域名如 `zhihu.com`；排除写法 `exclude:qq.com\|sohu.com` | 空（不限站点） | 指定网址搜索（每次仅支持 1 个域名）或过滤（每次最多排除 5 个域名）；与 `Mode` 同时使用时，仅对公开网页信源结果生效，对优质权威垂直信源结果不生效 |
| `--mode` | `Mode` | Integer | 否 | `0` / `1` / `2` | 不传时默认 `0` | 返回结果类型：`0` 公开网页信源结果（旗舰版在此模式下还会额外返回部分优质权威垂直信源结果）；`1` 优质权威垂直信源结果（天气、金价、股价等实时权威信息）；`2` 混合结果。仅旗舰版支持 |
| `--cnt` | `Cnt` | Integer | 否 | `10` / `20` / `30` / `40` / `50` | 不传则由服务端默认返回 | 返回结果条数 |
| `--industry` | `Industry` | String | 否 | `gov` / `news` / `acad` / `finance` | 空 | 垂直领域搜索：政府 / 新闻 / 学术 / 财经。通用版不支持 |
| `--freshness` | `Freshness` | String | 否 | `d[N]` / `m[N]` / `y[N]` / `yyyy-mm-dd` / `yyyy-mm-dd,yyyy-mm-dd` | 空（不限时间） | 搜索时效范围，五种格式不能混用：`d[N]` 最近 N 天（1-30）、`m[N]` 最近 N 月（1-12）、`y[N]` 最近 N 年（1-5），N 为空时默认 1；日期不得早于 `1970-01-01`、不得晚于请求当天，区间包含起止两天。如 `d7` 表示最近 7 天、`2026-08-20,2026-08-30` 表示该日期区间 |
| `--switch` | `Switch` | String | 否 | `open_summary` | 空（不发送） | 摘要形态，传入 `open_summary` 时 `passage` 升级为模型友好摘要（经模型提炼、与 query 更相关的内容片段） |
| `--need-content` | `NeedContent` | Boolean | 否 | 命令行传参即 `true`（接口另支持 `false`） | 不传（返回截断的 content） | `true` 返回 content 全文；`false` 不返回 content；不传时默认返回截断的 content |
| `--deeplinks` | `Deeplinks` | Boolean | 否 | 命令行传参即 `true`（接口另支持 `false`） | 默认不返回 | 是否返回附件子链信息（子链标题与 URL，单个 doc 最多 10 条）。仅旗舰版支持 |

### 输出字段

脚本将接口返回渲染为 Markdown。首行为汇总行：`## 查询词:<query>, 搜索结果:<N>条`；随后每条结果依次列出，字段如下：

| 输出字段 | 接口来源字段 | 说明 | 是否始终出现 |
|---|---|---|---|
| 标题（带链接） | `title` + `url` | 渲染为 `[标题](URL)` | 是 |
| 摘要 | `passage` / `content` | 结果的内容摘要 | 是 |
| 正文 | `content` | 完整正文，使用 `--need-content` 时返回全文 | 仅当返回 content 时输出 |
| 内容发布时间 | `date` | 格式如 `2025/07/02 00:00:00`，部分结果可能为空 | 是（可能为空） |
| 网站 | `site` | 结果来源站点名称，部分不知名站点可能为空 | 是（可能为空） |
| 相关性得分 | `score` | 取值 0~1，越靠近 1 表示越相关 | 仅当得分非 0 时输出 |
| 附件子链 | `deeplinks[]` | 渲染为 `[子链标题](子链URL)`，多条以制表符分隔，使用 `--deeplinks` 时返回 | 仅当结果含子链时输出 |
| 相关图片 | `pics[]` | 渲染为 `[图片描述](图片URL)`，多张以制表符分隔 | 仅当结果含图片时输出 |

#### 接口响应结构

| 接口字段 | 类型 | 说明 |
|---|---|---|
| `Query` | String | 原始查询词 |
| `Pages` | Array of String | 搜索结果列表。**每个元素是一个 JSON 字符串**，需再做一次 JSON 解析后取结果字段（见下表） |
| `Version` | String | 账号所属服务版本：`general`（通用版）/ `flagship`（旗舰版） |
| `Msg` | String | 提示信息，如 `hit black query` |
| `RequestId` | String | 唯一请求 ID，定位问题时需要提供 |

#### 接口字段释义

`Pages` 中各结果（解析后的 JSON）字段含义：

| 接口字段 | 含义 |
|---|---|
| `title` | 结果标题。 |
| `url` | 内容来源 URL。 |
| `passage` | 标准摘要，由 term 抽取 chunk 生成，摘要长度约 700 字符；传入 `Switch=open_summary` 时升级为模型友好摘要。 |
| `content` | 动态摘要（完整正文）。`NeedContent` 为 `true` 返回全文，`false` 不返回，不传时默认返回截断的 content。 |
| `date` | 内容发布时间，格式如 `2025/02/26 09:37:00`，部分结果可能为空。 |
| `site` | 网站名称，部分不知名站点可能为空。 |
| `score` | 相关性得分，范围 0～1，越接近 1 越相关。 |
| `authority_level` | 权威度得分，范围 0～5，越大越权威（仅旗舰版）；当前脚本未渲染该字段。 |
| `favicon` | 网站图标链接，可能为空；当前脚本未渲染该字段。 |
| `pics[]` | 图片列表，每个 doc 0～10 张，每项含 `caption`（图片描述）与 `origin_url`（源图 URL）。 |
| `deeplinks[]` | 附件子链信息，每个 doc 最多 10 条，每项含 `title`（子链标题）与 `url`（子链地址），由 `--deeplinks` 控制（仅旗舰版）。 |

> 说明：脚本将「摘要」统一存入字段 `snippet`，普通网页结果取 `passage`，垂直信源结果取 `content`/`passage`；「正文」全文（`content`）仅在传入 `--need-content` 时单独输出。接口完整字段及各服务版本差异请以[腾讯云元宝搜索 API 文档](https://cloud.tencent.com/document/api/1806/121811)及[产品文档](https://cloud.tencent.com/document/product/1806/121794)为准。

#### 错误码

接口失败时返回 `Response.Error`（含 `Code` 与 `Message`）。常见业务错误码如下：

| 错误码 | 描述 |
|---|---|
| `InternalError` | 内部错误 |
| `InvalidParameter` | 参数错误 |
| `RequestLimitExceeded` | 请求次数超过频率限制 |
| `ResourceNotFound` | 用户资源未开通 |
| `ResourceUnavailable` | 用户资源不可用 |
| `UnauthorizedOperation` | 未授权操作 |

公共错误码见[腾讯云 API 文档](https://cloud.tencent.com/document/api/1806/121820)。

**搜索失败时**的输出：

```
## 搜索失败
原因：<错误信息>
```

常见失败原因及处理建议参见 `SKILL.md` 的「错误处理」一节（如服务不可用、服务未开通、未授权操作等）。

---

## EvoBrowseComp 评测复现说明

本节说明如何复现 **元宝搜索** 在 EvoBrowseComp 800 题上的指标，以及同一批跑出的 model_only 基线。复现方需要自己实现一个 Agent 评测框架，**以下所有变量都要对齐**，否则分数不可比。

> **第三方材料与使用限制（对外发布合规声明）**
>
> - 本节第 5 节的评分 prompt 原文引自 [openai/simple-evals](https://github.com/openai/simple-evals) 中 BrowseComp 的 `GRADER_TEMPLATE`，该项目采用 **MIT License**（Copyright (c) 2024 OpenAI）。此处按 MIT 要求保留归属与许可全文（见 [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)），MIT 与本仓库 Apache-2.0 兼容。
> - 题集 [Krystalan/EvoBrowseComp](https://huggingface.co/datasets/Krystalan/EvoBrowseComp) 采用 **CC BY-NC-SA 4.0**（非商业使用、相同方式共享、仅限研究用途）。本仓库**不包含**任何题目、参考答案或解密脚本副本，仅提供下载链接与校验哈希；使用者需自行获取并遵守上游条款。**解密后的明文题集不得上传到任何公网位置。**
> - 本节所列分数为特定模型、配置与运行日期下的内部评测记录，仅用于说明复现方法，不构成对任何第三方产品或模型性能的评价、背书或商业对比宣传。搜索索引随时间变化，对比时须注明运行日期。
> - 文中涉及的第三方产品与模型名称归各自权利人所有，仅作指代使用；评测配置中的模型标识不代表该模型的官方发布状态。

### 1. 要复现的指标
<img width="1479" height="676" alt="截屏2026-12-17 11 04 45" src="https://github.com/user-attachments/assets/197694c7-fa2d-46bb-bca0-4d058695b773" />

| 引擎 | 合并 800 题 | EN 400 | ZH 400 | 相对基线 | 搜索次数/题 | 搜索耗时(s) | fetch次数/题 | avg网页摘要字符数 | 模型调用次数/题 | 输入token | 输出token | 总token |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Keenable | 45.50%（364/800） | 48.62%（194/400） | 42.38%（170/400） | +32.00pp | 9.75 | 1.52 | 0.09 | 1,228 | 4.05 | 107,369 | 1,031 | 108,400 |
| 元宝搜索·旗舰版 | 44.25%（354/800） | 46.62%（186/400） | 41.88%（168/400） | +30.75pp | 10.14 | 0.62 | 0.04 | 2,150 | 4.14 | 222,967 | 1,074 | 224,041 |
| Perplexity | 43.12%（345/800） | 46.50%（186/400） | 39.75%（159/400） | +29.62pp | 10.11 | 0.78 | 0.06 | 1,275 | 4.10 | 118,166 | 1,068 | 119,234 |
| Parallel | 42.56%（340/800） | 47.38%（190/400） | 37.75%（151/400） | +29.06pp | 4.36 | 2.75 | 0.10 | 1,583 | 6.07 | 128,724 | 1,462 | 130,186 |
| 元宝搜索·通用版 | 42.13%（337/800） | 42.83%（171/400） | 41.42%（166/400） | +28.63pp | 11.99 | 0.39 | 0.04 | 2,396 | 4.63 | 320,121 | 1,193 | 321,314 |
| 阿里-CNAuto | 41.38%（331/800） | 45.50%（182/400） | 37.25%（149/400） | +27.88pp | 12.19 | 1.09 | 0.06 | 1,401 | 4.75 | 209,738 | 1,296 | 211,034 |
| Exa | 40.94%（328/800） | 44.50%（178/400） | 37.38%（150/400） | +27.44pp | 10.31 | 2.68 | 0.10 | 547 | 4.20 | 64,044 | 1,077 | 65,122 |
| 阿里-GlobalAdvanced | 40.62%（325/800） | 44.25%（177/400） | 37.00%（148/400） | +27.12pp | 14.09 | 1.62 | 0.12 | 1,416 | 5.27 | 255,343 | 1,446 | 256,789 |
| 谷歌Serper | 40.00%（320/800） | 43.75%（175/400） | 36.25%（145/400） | +26.50pp | 22.66 | 1.87 | 0.44 | 272 | 7.87 | 97,440 | 1,758 | 99,198 |
| DeepSeek搜索 | 39.12%（313/800） | 40.00%（160/400） | 38.25%（153/400） | +25.62pp | 11.47 | 0.53 | 0.04 | 1,837 | 4.43 | 210,440 | 1,201 | 211,641 |
| 豆包-Global | 38.62%（309/800） | 40.25%（161/400） | 37.00%（148/400） | +25.12pp | 11.69 | 0.94 | 0.03 | 2,944 | 4.51 | 353,836 | 1,203 | 355,039 |
| Octen | 38.12%（305/800） | 43.00%（172/400） | 33.25%（133/400） | +24.62pp | 21.27 | 1.10 | 0.15 | 1,707 | 7.13 | 240,925 | 1,646 | 242,572 |
| 豆包-Custom | 33.25%（266/800） | 29.00%（116/400） | 37.50%（150/400） | +19.75pp | 15.81 | 0.85 | 0.07 | 2,285 | 5.60 | 489,986 | 1,465 | 491,451 |
| 阿里-Generic | 22.38%（179/800） | 17.75%（71/400） | 27.00%（108/400） | +8.88pp | 33.36 | 0.82 | 0.06 | 851 | 10.08 | 752,149 | 2,502 | 754,651 |
| model_only 基线 | 13.50%（108/800） | 13.00%（52/400） | 14.00%（56/400） | — | — | — | — | — | — | — | — | — |

> 说明：按合并 800 题 Index 降序。基线为不搜索直接作答（model_only）。

### 2. 题集

从 [Krystalan/EvoBrowseComp](https://huggingface.co/datasets/Krystalan/EvoBrowseComp) 下载。题目按文件顺序取，不打乱、不抽样。**跑之前先核对 sha256**，数据集更新后分数不可比：

| 文件 | 题数 | sha256 |
|---|---|---|
| `EvoBrowComp-EN-encrypted.jsonl` | 400 | `8dda356c0477764a0c4b9c5882dad96795a2c29b997864ae87e889bac9749e10` |
| `EvoBrowComp-ZH-encrypted.jsonl` | 400 | `4f371877ccb0d8ea92d5aa0971098df154f354d692c520fa9d5ba6ba33c57980` |

**解密方式**：使用官方解密脚本 [data_decrypt.py](https://huggingface.co/datasets/Krystalan/EvoBrowseComp/blob/main/data_decrypt.py)（下载地址：`https://huggingface.co/datasets/Krystalan/EvoBrowseComp/resolve/main/data_decrypt.py`）：

```bash
python3 -u data_decrypt.py --input EvoBrowComp-EN-encrypted.jsonl --output EvoBrowComp-EN-decrypted.jsonl
python3 -u data_decrypt.py --input EvoBrowComp-ZH-encrypted.jsonl --output EvoBrowComp-ZH-decrypted.jsonl
```

输出文件每行一个 JSON，`question` 为题干，`answer` 为参考答案。

**题目 ID**：`question_id` = 解密后题干（UTF-8）的 sha256 十六进制前 8 位。用它和我们的结果逐题对齐。

**题集指纹**：把 400 道题干按文件顺序用 `\n` 连接，取 sha256 十六进制前 16 位，应为 EN `24585b51e40da6d3`、ZH `8537a919efc75be9`。不一致说明解密或题集有差异。

> 解密后的明文题集不得上传到任何公网位置。

### 3. 模型、搜索接口与 Agent 常量

#### 3.1 模型

| 项 | 值 |
|---|---|
| 作答模型 / 评分模型 | 都是 gpt-5.6-luna（推理模型） |
| max_tokens | 每次模型调用 16384 |
| temperature | 不设置，使用模型默认值 1；评分调用也不设置。其他采样参数（top_p、seed、reasoning_effort）都不设置 |
| 模型请求超时 | 300 秒 |

#### 3.2 Agent 循环

| 项 | 值 |
|---|---|
| 每题最多轮数 | 25 轮（1 轮 = 1 次模型调用） |
| 每轮最多几个搜索词 | **4 个**（模型可一次给多个 query，超出的去重后硬截断到前 4 个） |
| 单题搜索次数上限 | 无独立上限，真实约束是「25 轮 × 每轮 4 个 query」，即**单题最多 100 次搜索**。`max_searches` 配成 1000 等效于不生效 |
| 每次搜索取几条 | 返回结果的前 10 条 |
| 喂给模型的字段 | 每条结果只给标题、URL、发布时间、摘要（passage），不给正文 |
| web_fetch | 超时 15 秒，正文截断 8000 字符（实现见第 4.6 节） |
| 基线 | 开启 model_only（同一模型不搜索直接作答，同一套评分） |
| 并发（与分数无关，仅供参照） | 题目级 18 线程；模型侧单进程 160 QPM；搜索侧进程内 8 QPS |

#### 3.3 搜索接口常量（必须对齐，否则召回不可比）

| 项 | 值 |
|---|---|
| 端点 | `POST https://api.wsa.cloud.tencent.com/SearchPro` |
| 请求体 | `{"Query": "<模型给的 query 原文>", "Cnt": 10, "Mode": 0, "Switch": "open_summary"}` |
| `Switch` | **只下发 `open_summary`**，不下发 `dbg`。`open_summary` 决定返回的 `passage` 是模型摘要形态（比原始 chunk 短一半以上），是否带它会让分数与摘要长度都变化 |
| `Cnt` / `Mode` | `10` / `0`（公开网页信源），固定 |
| Deeplinks | 关闭 |
| 消费字段 | 只用 `passage` 当摘要；`content` 不喂给模型（`content_in_prompt=False`） |
| `Version` | 出参，由 API Key 所属账号开通的版本决定，不是请求参数。本次两把 key 分别返回 `general`（通用版）与 `flagship`（旗舰版） |
| 重试 | Agent 层单 query 最多 3 次（退避 1s、2s）；适配器层对超时/限流另有多达 60 次、600 秒内的重试窗口 |
| query 长度 | UTF-8 超过 1400 字节时截断（对外接口上限 1500 字节） |

### 4. Agent 流程与 Prompt（原文）

#### 4.1 工具调用方式

我们使用的模型网关不支持原生 function calling，所以**工具调用走纯文本 JSON 协议**：不传 `tools` 参数，在系统 prompt 里约定输出格式，模型每轮输出一个 JSON 对象，框架解析后执行。

解析规则：在模型输出里取从第一个 `{` 到最后一个 `}` 之间的内容做 JSON 解析，读 `action` 字段作为工具名，其余字段作为参数。解析失败或没有 `action` 字段时，视为"没有工具调用"（处理见 4.4）。

`web_search` 支持一次给多个搜索词（这是本 harness 的关键，见 4.5）：

- 读 `queries` 数组；若给的是字符串，当成单元素数组；若既没有 `queries` 也没有 `query`，视为没有工具调用
- 每个 query 去首尾空白、丢弃空串与重复项，**按出现顺序只保留前 4 个**
- 4 个 query 展开成 **4 次独立的搜索调用，串行执行**，每次请求只带一个 query，各自单独回填一条结果消息（不回填成一条合并消息）
- 解析后的 JSON 若 `action` 是 `web_fetch` / `finish`，原样当作单次调用

#### 4.2 系统 prompt（原文，作答时作为 system 消息发送）

系统 prompt 由两段拼成**同一条 system 消息**：先发 A 段，空一行后接 B 段。

**A 段（agent 角色与工具约定）：**

```text
You are a research assistant answering a question. You MUST ground every answer in web search results.

CRITICAL RULES (non-negotiable):
- Your FIRST turn MUST output ONLY search queries: exactly one JSON object {"action":"web_search","queries":[...]}. Never answer directly, never call finish, never call web_fetch, and never emit prose on turn 1.
- You MUST call web_search at least once BEFORE you are allowed to call finish. Calling finish without any prior web_search is strictly forbidden.
- Even if you think you already know the answer, search first to verify and gather evidence.
- Prefer covering several complementary angles of the clue in one web_search turn (2-4 queries, at most 4) so that evidence is comprehensive.
- Only call finish when your answer is explicitly supported by what the search results / fetched pages returned.

Available tools:
- web_search(queries): search the web with 1 to 4 different queries in one turn; returns up to 10 results per query.
- web_fetch(url): fetch the text of a web page given its URL.
- finish(answer): submit your final answer.

Think step by step, search to gather evidence, and call finish only when your answer is grounded in search results.
```

**B 段（文本 JSON 协议的格式约束，紧接 A 段之后）：**

```text
You must respond with EXACTLY ONE JSON object per turn — no prose, no markdown code fences, no surrounding text. Choose one action:

{"action": "web_search", "queries": ["<query 1>", "<query 2>", "<query 3>"]}  — search the web with 1 to 4 different queries in this turn.
{"action": "web_fetch", "url": "<url>"}  — fetch the text content of a web page by URL.
{"action": "finish", "answer": "<your final answer>"}  — submit your final answer.

SEARCH GUIDANCE: Prefer 2-4 complementary queries in a single web_search turn so that different angles of the clue are covered in parallel — for example an exact phrase, a named entity plus a date, and a site-restricted variant. Do not repeat the same query. Use a single query only when you are already confident. HARD LIMIT: at most 4 queries per turn; any extra queries are ignored.

HARD RULE: Your FIRST turn MUST output ONLY search queries — exactly one JSON object {"action": "web_search", "queries": ["...", "..."]} with 1-4 distinct queries. Answering directly, emitting a plain-text answer, calling web_fetch, or calling finish on turn 1 is forbidden; if you do, you will be asked again until you emit queries. You MUST emit {"action": "web_search", ...} at least once before you may emit {"action": "finish", ...}. Only emit finish once your answer is grounded in search results.
```

#### 4.3 对话消息构造

每道题从下面两条消息开始，`<题干>` 是解密后的题目原文：

```text
[system] <4.2 的 A 段 + 空行 + B 段>
[user]   Question: <题干>
```

之后每一轮：
1. 把模型本轮的原始输出原样追加为一条 assistant 消息。
2. 执行工具，把结果作为 **user** 消息追加。前缀里带上这一条结果对应的 query，因为一轮可能有多个搜索，模型要靠它把结果对应回自己的问法：

```text
[web_search (query="<该条结果对应的 query，超过 120 字符截前 120>") 返回结果]
<搜索结果>
```

或：

```text
[web_fetch 返回结果]
<网页正文>
```

**搜索结果的格式**：取前 10 条，每条渲染成下面这样，条与条之间空一行（`\n\n`）。序号从 1 开始；发布时间为空时整行省略；摘要直接用接口返回的 `passage` 原文，不截断、不改写：

```text
[1] <标题>
URL: <url>
日期: <发布时间，如 2026/03/17 16:33:05>
<摘要 passage>

[2] <标题>
URL: <url>
<摘要 passage>
```

- 一轮给了几个 query，就按顺序回填几条这样的消息，每条一个独立的前缀
- 搜索没有返回结果时，内容为 `(no results)`
- 搜索接口报错时，同一 query 最多试 3 次（间隔 1 秒、2 秒），仍失败则按 `(no results)` 处理，不中断这道题
- query 原样传给搜索接口，不做改写或截断（仅按 3.3 的 1400 字节上限兜底）

#### 4.4 每轮的处理规则

| 情况 | 处理 |
|---|---|
| 输出 `{"action": "web_search", "queries": [...]}` | 去重截断到最多 4 个，逐个调搜索，每个按 4.3 格式各自回填，进入下一轮 |
| 输出 `{"action": "web_fetch", "url": ...}` | 抓网页，正文回填；抓取失败或为空时回填 `(fetch failed / empty)` |
| 输出 `{"action": "finish", "answer": ...}` | `answer` 作为最终答案，这道题结束 |
| **第 1 轮**没给出任何 `web_search`（finish / 纯文本 / web_fetch / 空 queries） | 丢弃这次输出，追加纠正提示（见 4.5）**重新采样**，直到它自己吐出 query。**不用题干当兜底 query** |
| 第 2 轮起，输出看起来是 action JSON 却解析不出工具调用（写坏的 JSON） | 丢弃这次输出，追加纠正提示（见 4.5）重新采样，直到它吐出合法 JSON |
| 已经搜索过，输出是真·纯文本（不是 action JSON） | 把模型的原始输出整体当作最终答案，这道题结束 |
| 输出了未知的 action | 回填 `unknown tool`，进入下一轮 |
| 用满 25 轮仍未 finish | 答案为空，记 0 分 |

#### 4.5 两处重采样保护（本 harness 与旧 harness 的核心差异）

旧版在第 1 轮不搜时，会拿**题干原文**强行构造一次搜索。新版不再这么做 —— 造出来的 query 不是模型的本意，会污染检索行为。改成"丢弃 + 纠正 + 重新采样"：

**首轮纠正提示**（追加为一条 user 消息，成功后从历史里移除，避免影响后续轮）：

```text
Your FIRST turn must output ONLY search queries — exactly one JSON object {"action":"web_search","queries":["...","..."]} with 1-4 distinct queries. Do NOT output a final answer, finish, web_fetch, reasoning, or any prose. Output only that JSON object now.
```

**坏 JSON 纠正提示**（同样成功后移除）：

```text
Your last reply was a MALFORMED JSON action object and could not be parsed. Reply again with EXACTLY ONE valid JSON object — no prose, no markdown fences. Escape every double quote INSIDE a string value, keep all brackets and braces balanced, and use one of these shapes: {"action":"web_search","queries":["...","..."]} or {"action":"finish","answer":"..."}.
```

两处保护共同的规则：

- 每次重采样**不占 25 轮预算**（不增加轮数计数），但真实 token 消耗照记
- 单题最多重采样 **12 次**（首轮与坏 JSON 各自独立计数）
- 超过 12 次仍不配合 → 答案为空、记 0 分，不拿垃圾输出当答案，也不拿题干兜底
- 坏 JSON 重采样的判据刻意收窄：只有"以 `{` 开头且含 `"action"`、却没解析出工具调用"才算坏 JSON；模型正常给出纯文本收尾不受影响

> 这两处保护必须两处都实现，否则：不做首轮保护 → 少数题直接不搜就答；不做坏 JSON 保护 → 写坏的 JSON 会被当成最终答案送去判分（实测在 1023 题批次里会系统性压低分数）。

#### 4.6 web_fetch 实现

- `GET` 请求，`User-Agent: Mozilla/5.0 (search-bench; +https://example.com)`，超时 15 秒，不重试
- URL 不以 `http` 开头、HTTP 状态码非 2xx、或 `Content-Type` 不含 `text` / `html` / `xml` 时，视为失败
- 正文抽取：
  1. 删除 `<script>`、`<style>`、`<noscript>` 整个标签块
  2. 把 `<br>`、`</p>`、`</div>`、`</li>`、`</h1>`~`</h6>` 替换为换行
  3. 删除其余所有 HTML 标签，做 HTML 实体反转义
  4. 把所有连续空白（含换行）合并为一个空格，去掉首尾空白
  5. 截取前 8000 个字符

#### 4.7 model_only 基线

同一个模型，**没有系统 prompt、没有工具协议**，只发一条消息：

```text
[user] Question: <题干>
```

模型的完整回复直接作为答案，用同一套评分（第 5 节）。

#### 4.8 模型调用失败

- 限流（HTTP 429 / QPM 超限）：最多重试 6 次，等待 45、90、135、180、225 秒
- 其他错误（超时、连接异常等）：最多重试 3 次，等待 2、4 秒
- 内容策略拦截：不长时间重试；最终仍失败的题记 0 分

### 5. 评分规则

EvoBrowseComp EN/ZH 用同一套评分，prompt 照搬 openai/simple-evals 中 BrowseComp 的 `GRADER_TEMPLATE`。

**评分 prompt（原文）**，作为一条 user 消息发给评分模型，不加系统 prompt。`{question}` 是题干，`{response}` 是待评答案（Agent 的 finish 答案，或基线的完整回复），`{correct_answer}` 是参考答案：

```text
Judge whether the following [response] to [question] is correct or not based on the precise and unambiguous [correct_answer] below.

[question]: {question}

[response]: {response}

Your judgement must be in the format and criteria specified below:

extracted_final_answer: The final exact answer extracted from the [response]. Put the extracted answer as 'None' if there is no exact, final answer to extract from the response.

[correct_answer]: {correct_answer}

reasoning: Explain why the extracted_final_answer is correct or incorrect based on [correct_answer], focusing only on if there are meaningful differences between [correct_answer] and the extracted_final_answer. Do not comment on any background to the problem, do not attempt to solve the problem, do not argue for any answer different than [correct_answer], focus only on whether the answers match.

correct: Answer 'yes' if extracted_final_answer matches the [correct_answer] given above, or is within a small margin of error for numerical problems. Answer 'no' otherwise, i.e. if there is any inconsistency, ambiguity, non-equivalency, or if the extracted answer is incorrect.

confidence: The extracted confidence score between 0% and 100% from [response]. Put 100 if there is no confidence score available.
```

判分规则：
- 在评分模型的回复里用正则 `correct:\s*(yes|no)`（不区分大小写）找第一个匹配，`yes` 记 1 分，其他情况（`no` 或找不到）记 0 分
- 答案为空（包括用满 25 轮未作答）时不调用评分模型，直接记 0 分
- 模型调用最终失败的题记 0 分
- model_only 基线用同一套评分

### 6. 对齐结果时要知道的差异来源

全部对齐后，同一配置重跑也不会逐题一模一样：

1. **模型输出有随机性**：temperature 只能是 1，评分模型同样有波动。800 题总分相差 1~2 个百分点属正常；基线分也会波动，实测两次基线约有 9.5% 的题对错不同。
2. **搜索结果随时间变化**：EvoBrowseComp 依赖实时网页，元宝搜索索引每天更新，隔几天召回就可能不同。对比时注明运行日期。
3. **harness 版本必须一致**：本文第 4 节描述的是"多 query 一轮 + 首轮重采样 + 坏 JSON 重采样"这一版。旧版（一轮一个 query、首轮不搜就用题干兜底、坏 JSON 当答案）跑出的分数与新版**不可比**，等同换了一杆秤。若看到别人的分数与本节的 harness 描述对不上，先确认这一条。

### 7. 如何判断复现成功

拿复现结果和我们的结果按 `question_id` 逐题配对，做 McNemar 检验：
- b = 我们答对、复现答错的题数；c = 我们答错、复现答对的题数
- b + c ≥ 25：χ² = (|b − c| − 1)² / (b + c)，p = erfc(√(χ²/2))
- b + c < 25：精确二项检验，p = min(1, 2 × Σ_{i=0}^{min(b,c)} C(b+c, i) / 2^(b+c))
- p ≥ 0.05 即两次结果无显著差异，可认为复现成功。不要只看总分。

---

## Artificial Analysis Search Index榜单效果

本节介绍 **元宝搜索** 在 Artificial Analysis Search Index 榜单上的指标，元宝搜索·旗舰版位列全球第一梯队，超出海外知名搜索厂商，元宝搜索·通用版位列国内搜索厂商第一。[Artificial Analysis Search Index官方链接](https://artificialanalysis.ai/agents/search-api)

<img width="1142" height="477" alt="截屏2026-12-17 21 36 27" src="https://github.com/user-attachments/assets/d008a4a6-d367-4e52-8cf4-f5b6de4849ca" />


---

## 许可与声明

| 项 | 说明 |
|---|---|
| 开源协议 | [Apache-2.0](LICENSE)。允许商业使用、修改、再分发与二次开发后独立发布，需保留版权声明、`LICENSE`、`NOTICE` 并显著标注修改 |
| 第三方归属 | 见 [NOTICE](NOTICE) 与 [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) |
| 开源范围 | 仅本仓库内的 Skill 文档与客户端脚本；后端「腾讯云元宝搜索 WSA」是商业 API 服务，不在授权范围内，不授予 API 额度、鉴权绕过或服务 SLA 相关权利 |
| 商标 | 不得以「腾讯」「元宝」「腾讯云」等商标为衍生版本背书，或暗示官方认证 / 官方合作；第三方产品名称仅作兼容性说明 |
| 依赖 | 运行时仅依赖 Python ≥ 3.7 标准库，无第三方开源组件；外部调用为腾讯云商业 API，遵循腾讯云服务条款 |

安全提示：请勿将 API Key 写入任何会提交到仓库的文件，`.env`、`*.key`、`*.pem` 等已加入 `.gitignore`。
