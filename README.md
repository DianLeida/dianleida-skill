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

下载 `dist/dianleida-1688-connector-1.0.0.zip`，在客户端的连接器 / 扩展市场导入入口选择该 zip，按提示填 Secret Key。

不支持导入的客户端，在 MCP 配置里填三项：

    名称：dianleida-1688
    地址：https://mcp.dianleida.net/mcp
    请求头：secret-key = 你的 Secret Key

服务地址只有一个：`https://mcp.dianleida.net/mcp`。`https://www.dianleida.net/mcp` 是官网介绍页，不是接口地址。

### 3. 装技能包

下载 `dist/dianleida-skill-1.1.0.zip`，在客户端「导入技能」入口选择该 zip。

## 它到底能干嘛

| 场景 | 说明 |
| --- | --- |
| 商品搜索 / 找货 | 按关键词、类目、价格带、起批量筛 1688 商品 |
| 跨境商品搜索 | 专为跨境卖家调过的搜索结果 |
| 热销榜单 | 周榜 / 月榜 / 类目榜，看真实销量与增速 |
| 类目浏览 | 从一级类目逐层下钻，定位细分赛道 |
| 商品详情 | 价格阶梯、SKU、销量、铺货店铺数 |
| 以图搜同款 | 上传图片反查 1688 同款 / 相似款货源 |
| 全网以图搜 | 支持 TikTok / Amazon / 1688 多平台比价找同款 |
| 供应商与店铺 | 店铺榜、店铺深度分析、供应商评估 |
| 监控跟踪 | 商品 / 店铺加监控，跟踪价格与销量变化 |

## 仓库里有什么

- `SKILL.md` — 技能主文件：触发条件、连接器识别、调用流程
- `references/` — 工具入参出参与参数枚举
- `point-protection.md` — 积分消耗规则与省积分策略
- `mcp/` — MCP 连接器源码：`.mcp.json`、`connector.json`、`credential-config.json`、图标
- `dist/` — 两个可直接导入的分发包
- `manifest.yaml`、`CHANGELOG.md`、`LICENSE`、`icon.png`

`mcp/` 和 `dist/` 不影响技能加载，技能只看根目录的 `SKILL.md`。

## 版本

- 技能包：`1.1.0`
- 连接器：`1.0.0`

## 链接

- 官网：https://www.dianleida.net
- MCP 文档：https://www.dianleida.net/mcp/docs/
- 开通 / 充值：https://www.dianleida.net/mcp/buy/
- 反馈：本仓库提 Issue
