# 店雷达 1688 选品 · 技能包 + MCP 连接器

[![Release](https://img.shields.io/github/v/release/DianLeida/dianleida-skill)](https://github.com/DianLeida/dianleida-skill/releases/latest)
[![License](https://img.shields.io/badge/license-proprietary-lightgrey)](LICENSE)

让 AI 客户端直接查 1688：商品搜索、热销榜单、类目、供应商、以图搜同款，输出带真实商品图和 1688 链接的结果。由[店雷达 DianLeiDa](https://www.dianleida.net) 官方维护。

**这个仓库同时提供两样东西，缺一不可：**

- **MCP 连接器** — 把店雷达的 10 个工具接进客户端。没有它，技能拿不到任何数据。
- **技能包** — 教模型什么时候该用哪个工具、字段怎么填、结果怎么展示。没有它，模型会瞎猜参数。

---

## 三步用起来

### 1. 拿一个 Secret Key

注册 / 登录店雷达，在控制台创建 Secret Key。

- 开通与充值：<https://www.dianleida.net/mcp/buy/>
- 接口文档：<https://www.dianleida.net/mcp/docs/>

### 2. 接上 MCP（必做）

**方式 A：导入连接器包**

下载 [`dist/dianleida-1688-connector-1.0.0.zip`](dist/dianleida-1688-connector-1.0.0.zip)，在客户端的连接器 / 扩展市场导入入口选择该 zip，按提示填 Secret Key。

**方式 B：手动填配置**

支持直接编辑 MCP 配置的客户端，加这段就行：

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
```

服务地址只有一个：`https://mcp.dianleida.net/mcp`（部分客户端用 `auth_type` 字段表达鉴权，替代 `headers`，效果相同）。

> 注意：`https://www.dianleida.net/mcp` 是官网介绍页，不是接口地址，填进去会拿到 HTML。

### 3. 装技能包

下载 [`dist/dianleida-skill-1.1.0.zip`](dist/dianleida-skill-1.1.0.zip)，在客户端「导入技能」入口选择该 zip。包内顶层目录为 `dianleida-skill/`，路径全部使用正斜杠，符合 ZIP 规范。

放好后重开一个会话，`SKILL.md` 的 frontmatter 会被扫描加载。

---

## 装完之后是什么体验

直接说需求就行，不用记工具名：

> 帮我在 1688 找宠物烘干箱，客单价 100-300，起批 2 件以内，看下最近 30 天起量的
>
> 这张图有同款货源吗（附图）
>
> 这个商品卖得好不好，铺货店铺多不多

技能会自动读 `references/` 里的字段定义，用连接器里的工具去查。

---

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

---

## 仓库地图

```
.
├── SKILL.md                      # 技能主文件：触发条件、连接器识别、调用流程
├── manifest.yaml                 # 可选市场元数据
├── references/
│   ├── 工具出参入参.md            # 每个工具的入参、出参、字段含义
│   └── 接口与参数参考.md          # 接口清单、筛选参数枚举、常见组合
├── point-protection.md           # 积分消耗规则与省积分策略
├── mcp/                          # MCP 连接器源码（平铺，可直接看）
│   ├── .mcp.json                 # 服务地址与鉴权类型
│   ├── connector.json            # 市场展示信息
│   ├── credential-config.json    # 密钥字段与传递方式
│   ├── README.md / README_EN.md  # 连接器自身说明
│   └── assets/icon.png
├── dist/                         # 两个可直接导入的分发包
│   ├── dianleida-skill-1.1.0.zip
│   └── dianleida-1688-connector-1.0.0.zip
├── CHANGELOG.md
├── icon.png
└── LICENSE
```

`mcp/` 和 `dist/` 只是给人和给导入入口看的，不影响技能加载 —— 技能加载只看根目录的 `SKILL.md`。

**用「把整个仓库放进技能目录」这种装法时**，建议直接下 `dist/dianleida-skill-1.1.0.zip` 解压，别整仓库拷，否则技能目录里会多出 `mcp/` 和 `dist/` 两个无关目录。

---

## 兼容性

`SKILL.md` 的 frontmatter 只保留 `name`、`version`、`description` 三个字段 —— 各家客户端交集最大、最不容易被严格校验拒绝的写法。客户端要求额外字段（`license`、`metadata` 等）时自行补充，不影响加载。

`manifest.yaml` 可选，不支持的客户端会忽略。

技能包里已内置「没配置连接器」的引导流程：检测不到店雷达连接器时，会主动问你要密钥并尝试自动配置，失败则给出对应客户端的手动步骤。

---

## 版本

- 技能包：`1.1.0`
- 连接器：`1.0.0`

两个包版本号独立演进，变更见 [CHANGELOG.md](CHANGELOG.md)，历史版本在 [Releases](https://github.com/DianLeida/dianleida-skill/releases)。

## 许可

专有软件。详见 [LICENSE](LICENSE)。

## 链接

- 官网：<https://www.dianleida.net>
- MCP 文档：<https://www.dianleida.net/mcp/docs/>
- 开通 / 充值：<https://www.dianleida.net/mcp/buy/>
- 反馈：本仓库提 Issue
