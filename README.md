# 店雷达 1688 选品 · 技能包 + MCP 连接器

[![Release](https://img.shields.io/github/v/release/DianLeida/dianleida-skill)](https://github.com/DianLeida/dianleida-skill/releases/latest)

让 AI 客户端直接查 1688：商品搜索、热销榜单、类目、供应商、以图搜同款，输出带真实商品图和 1688 链接的结果。由[店雷达 DianLeiDa](https://www.dianleida.net) 官方维护。

**这个仓库同时提供两样东西，缺一不可：**

- **MCP 连接器** — 把店雷达的 10 个工具接进客户端。没有它，技能拿不到任何数据。
- **技能包** — 教模型什么时候该用哪个工具、字段怎么填、结果怎么展示。没有它，模型会瞎猜参数。

## 三步用起来

### 1. 拿一个 Secret Key

注册 / 登录店雷达，在控制台创建 Secret Key。

- 开通与充值：https://www.dianleida.net/mcp/buy/
- 接口文档：https://www.dianleida.net/mcp/docs/

### 2. 接上 MCP（必做）

打开 `dist/dianleida-1688-connector-1.0.0.zip`，在客户端的连接器 / 扩展市场导入入口选择该 zip，按提示填 Secret Key。

不支持导入的客户端，直接填这段配置：

```json
{
  "mcpServers": {
    "dianleida-1688": {
      "type": "http",
      "url": "https://mcp.dianleida.net/mcp",
      "headers": { "secret-key": "你的 Secret Key" }
    }
  }
}
