# 店雷达 1688 选品技能 · dianleida-skill

Agent 技能包（Agent Skill），让支持 Skill 机制的 AI 客户端直接调用**店雷达（dld）MCP** 做 1688 选品，输出带真实商品图和 1688 链接的结果。

由 [店雷达 DianLeiDa](https://www.dianleida.net) 官方维护。

## 能力

| 场景 | 说明 |
| --- | --- |
| 商品搜索 / 找货 | 按关键词、类目、价格带、起批量等条件筛 1688 商品 |
| 热销榜单 | 周榜 / 月榜 / 类目榜，看真实销量与增速 |
| 类目浏览 | 从一级类目逐层下钻，定位细分赛道 |
| 商品详情 | 单个 offer 的价格阶梯、SKU、销量、铺货店铺数 |
| 以图搜同款 | 上传图片反查 1688 同款 / 相似款货源 |
| 供应商与店铺 | 店铺榜、店铺深度分析、供应商评估 |
| 趋势新品 | 近期起量的新品与蓝海词 |
| 监控跟踪 | 商品 / 店铺加监控，跟踪价格与销量变化 |

## 仓库结构

```
.
├── SKILL.md                     # 技能主文件（frontmatter + 完整调用指引）
├── manifest.yaml                # 可选元数据，供技能市场读取
├── references/
│   ├── 工具出参入参.md          # 每个 MCP 工具的入参、出参与字段含义
│   └── 接口与参数参考.md        # 接口清单、筛选参数枚举、常见组合
├── point-protection.md          # 积分消耗规则与省积分策略
├── CHANGELOG.md
├── icon.png
└── dist/
    └── dianleida-skill-1.1.0.zip  # 可直接导入的分发包
```

## 前置条件：接入店雷达 MCP

技能本身不含数据，必须配一个店雷达 MCP 连接器：

- 服务地址：`https://www.dianleida.net/mcp`
- 文档：<https://www.dianleida.net/mcp/docs/>
- 开通 / 充值：<https://www.dianleida.net/mcp/buy/>

客户端接入 MCP 的方式各不相同，按你所用客户端的 MCP 配置说明填写上面的地址即可。

## 安装

### 方式一：导入分发包

下载 `dist/dianleida-skill-1.1.0.zip`，在客户端的「导入技能」入口选择该 zip。包内顶层目录为 `dianleida-skill/`，所有路径使用正斜杠，符合 ZIP 规范。

### 方式二：放入技能目录

把整个仓库内容放到客户端的用户技能目录下，目录名保持 `dianleida-skill`：

- 豆包：`%LOCALAPPDATA%\Doubao\User Data\Profile <n>\.doubao\agent_mode\workspace\.user_skills\dianleida-skill\`
- 其他客户端：查其文档中的 `skills` / `user_skills` 目录

放好后重开一个会话，SKILL.md 的 frontmatter 会被扫描加载。

### 方式三：作为仓库引用

支持「从 git 仓库添加技能」的客户端，直接填本仓库地址即可。

## 兼容性说明

`SKILL.md` 的 frontmatter 只保留 `name`、`version`、`description` 三个字段，这是各家客户端交集最大、最不容易被严格校验拒绝的写法。若你的客户端要求额外字段（如 `license`、`metadata`），自行补充即可，不影响加载。

`manifest.yaml` 是可选文件，不支持的客户端会忽略。

## 版本

当前 `1.1.0`，变更见 [CHANGELOG.md](./CHANGELOG.md)。

## 许可

专有软件。详见 [LICENSE](./LICENSE)。

## 链接

- 官网：<https://www.dianleida.net>
- MCP 文档：<https://www.dianleida.net/mcp/docs/>
- 反馈：在本仓库提 Issue
