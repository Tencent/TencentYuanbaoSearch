# 元宝搜索 MCP — 接入指南

元宝搜索除 Skill 方式外，也以 **MCP（Model Context Protocol）服务** 的形式提供，支持 MCP 的 Agent / 客户端无需安装脚本，配置一个远程地址即可获得联网搜索能力。

| 接入方式 | 适用场景 | 依赖 |
|---|---|---|
| Skill（[`tencent-yuanbao-search/`](../tencent-yuanbao-search/)） | 支持 Agent Skills 的 Agent | 本地 Python ≥ 3.7 |
| **MCP（本目录）** | 支持 MCP 的 Agent / 客户端 | 无需本地运行环境 |

两种方式调用同一个后端搜索服务，参数与返回结果一致，按需任选其一。

---

## 一、服务信息

| 项 | 值 |
|---|---|
| 服务地址 | `https://api.wsa.cloud.tencent.com/Mcp` |
| 传输方式 | **Streamable HTTP**（不支持 SSE、stdio，stdio 客户端见第三节方式 C） |
| 鉴权 | 请求头 `Authorization: Bearer <API Key>` |
| 提供工具 | `SearchPro`（联网搜索） |

## 二、获取 API Key

- **[开通服务](https://console.cloud.tencent.com/wsapi/index?tab=apikey)**：登录腾讯云元宝搜索控制台，开通服务。（元宝搜索服务有多个版本，使用时将根据您开通的实际版本提供相应服务，不同版本间的功能差异请参照[产品文档](https://cloud.tencent.com/document/product/1806/121794)）
- **[创建 API Key](https://console.cloud.tencent.com/wsapi/index?tab=apikey)**：创建服务 API Key（形如 `sk-xxxxxxxx`）并保存。
- **[免费额度](https://console.cloud.tencent.com/wsapi/activity)**：查看免费额度发放规则，具体规则以页面信息为准。

> 下文配置示例中的 `sk-xxxxxxxx` 请替换为您自己的 API Key。

---

## 三、配置客户端

> 各客户端的配置文件位置与字段名可能随版本变化，以下示例供参考，请以对应客户端官方文档为准。

### 方式 A：通用 JSON 配置（Cursor、CodeBuddy 等）

在客户端的 MCP 配置文件（通常为 `mcp.json`）中加入：

```json
{
  "mcpServers": {
    "tencent-yuanbao-search": {
      "type": "streamableHttp",
      "url": "https://api.wsa.cloud.tencent.com/Mcp",
      "headers": {
        "Authorization": "Bearer sk-xxxxxxxx"
      }
    }
  }
}
```

- 传输类型字段名因客户端而异（`streamableHttp` / `http` / `streamable-http`），选择 **Streamable HTTP** 对应的取值，**不要选 SSE**。
- 部分客户端可省略 `type`，根据 `url` 自动识别。

### 方式 B：命令行添加（Claude Code）

```bash
claude mcp add --transport http tencent-yuanbao-search https://api.wsa.cloud.tencent.com/Mcp \
  --header "Authorization: Bearer sk-xxxxxxxx"
```

### 方式 C：GUI 客户端 / 仅支持 stdio 的客户端

- **GUI 客户端**（如 Cherry Studio）：新增 MCP 服务器，类型选 **Streamable HTTP**，URL 填 `https://api.wsa.cloud.tencent.com/Mcp`，请求头填 `Authorization: Bearer sk-xxxxxxxx`。
- **仅支持 stdio 的客户端**（如 Claude Desktop）：通过 [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) 桥接（需 Node.js）：

```json
{
  "mcpServers": {
    "tencent-yuanbao-search": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://api.wsa.cloud.tencent.com/Mcp",
        "--header", "Authorization: Bearer ${TENCENTCLOUD_WSA_APIKEY}"
      ],
      "env": {
        "TENCENTCLOUD_WSA_APIKEY": "sk-xxxxxxxx"
      }
    }
  }
}
```

配置完成后重启客户端，在工具列表中看到 `SearchPro` 即表示接入成功。

---

## 四、验证（curl）

```bash
# 1. 查看工具清单（不消耗额度）
curl -s --compressed -X POST https://api.wsa.cloud.tencent.com/Mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# 2. 发起一次搜索（需 API Key，计入调用量）
curl -s --compressed -X POST https://api.wsa.cloud.tencent.com/Mcp \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TENCENTCLOUD_WSA_APIKEY" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"SearchPro","arguments":{"Query":"北京故宫"}}}'
```

> `--compressed` 让 curl 自动声明 `Accept-Encoding: gzip` 并解压 gzip 响应（服务端在请求带 `Accept-Encoding: gzip` 时压缩响应，可显著减小传输体积）。常规 MCP 客户端与 HTTP 库会自动协商并解压 gzip，无需额外配置。

返回中 `result.isError` 为 `false` 即表示调用成功。

---

## 五、工具说明：`SearchPro`

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `Query` | string | 是 | 搜索词 |
| `Mode` | integer | 否 | 返回结果类型：0 公开网页信源结果（默认）/ 1 优质权威垂直信源结果 / 2 混合结果（仅旗舰版） |
| `Site` | string | 否 | 指定网址搜索（如 `qq.com`）或过滤（如 `exclude:qq.com\|sohu.com`） |
| `Cnt` | integer | 否 | 返回结果条数：10 / 20 / 30 / 40 / 50 |
| `Industry` | string | 否 | 垂直领域：`gov` / `news` / `acad` / `finance`（通用版不支持） |
| `Switch` | string | 否 | 取值 `open_summary` 时返回模型友好摘要 |
| `Freshness` | string | 否 | 搜索时效范围，如 `d7`、`m3`、`y2`、`2026-08-20`、`2026-08-20,2026-08-30` |
| `Deeplinks` | boolean | 否 | 返回附件子链信息（仅旗舰版） |
| `NeedContent` | boolean | 否 | 是否返回 content 全文，不传默认返回截断 content |

- 参数取值与版本限制以[官方接口文档](https://cloud.tencent.com/document/product/1806/121811)为准；客户端实际可见的参数以服务 `tools/list` 返回为准。
- 通常无需手动填写参数，Agent 会根据 `tools/list` 中的参数说明自动构造调用。

### 返回结果

工具返回遵循 MCP 规范：

```json
{
  "content": [{ "type": "text", "text": "<SearchPro 接口返回的 JSON 字符串>" }],
  "isError": false
}
```

- `content[0].text` 为 JSON 字符串，解析后结构与 HTTP 接口 `SearchPro` 一致，搜索结果位于 `Response.Pages`，字段含义见 [根目录 README「接口字段释义」](../README.md#接口字段释义)。
- `isError` 为 `true` 时，错误信息位于 `content[0].text` 解析后的 `Response.Error.Code` / `Response.Error.Message`。

### 常见错误

| `Response.Error.Code` | 含义 | 处理建议 |
|---|---|---|
| `UnauthorizedOperation` | 未授权操作 | 检查请求头是否携带 `Authorization: Bearer <API Key>`，Key 是否完整有效；可在[控制台](https://console.cloud.tencent.com/wsapi/index?tab=apikey)重新创建 |
| `ResourceNotFound` | 服务未开通 | 登录[元宝搜索控制台](https://console.cloud.tencent.com/wsapi/index?tab=apikey)开通服务 |
| `ResourceUnavailable` | 服务不可用 | 登录[费用中心](https://console.cloud.tencent.com/expense/overview)检查账号是否欠费 |
| `RequestLimitExceeded` | 请求过于频繁 | 降低调用频率后重试 |
| `InvalidParameter` | 参数错误 | 按[官方接口文档](https://cloud.tencent.com/document/product/1806/121811)检查参数取值 |
| `InternalError` | 内部错误 | 稍后重试 |

---

## 六、使用限制

- 仅支持 **Streamable HTTP** 单次请求-响应，不支持 SSE 流式返回。
- 服务端不维护会话，无需配置 `Mcp-Session-Id`。
- 业务错误不通过 HTTP 状态码表达：请求被受理时 HTTP 状态码为 200，成功与否以 `isError` 判断。

## 安全建议

- 请勿将 API Key 写入会提交至代码仓库的配置文件；优先使用环境变量或客户端的密钥管理功能。
- Key 一旦泄露，请立即在腾讯云控制台吊销并重建。

## 声明

- 本目录仅为接入说明文档，依 **Apache-2.0** 开源，见仓库根目录 `LICENSE`、`NOTICE`、`THIRD_PARTY_LICENSES.md`。
- 后端「腾讯云元宝搜索 WSA」为商业 API 服务，不在开源授权范围内，使用前须自行申请 API Key 并遵守腾讯云服务条款。
- 文中提及的第三方客户端名称（Cursor、CodeBuddy、Claude Code、Claude Desktop、Cherry Studio 等）归各自权利人所有，仅用于说明配置方式，不代表官方合作、认证或背书。
