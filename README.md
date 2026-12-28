# wcpe — Plugin Marketplaces

WCPE 插件市场 1.3.1 为 **Claude Code** 和 **OpenAI Codex** 提供插件索引。两个市场各收录 7 个插件，版本由各插件仓库的清单提供。

从 0.4.0 起，`browser-review@wcpe` 自带录屏、播放器和 MCP 服务，安装插件即可使用，无需全局安装 CLI。宿主需能运行 Node.js 22.12+。首次采集会复用本机工具，缺少兼容组件时需要 npm 和网络。详见 [Web Review 安装说明](https://github.com/wcpe/web-review#安装)。

## 市场索引结构

```text
plugin-marketplaces/
├── .claude-plugin/
│   └── marketplace.json        # Claude Code 插件市场
├── .agents/
│   └── plugins/
│       └── marketplace.json    # OpenAI Codex 插件市场
└── README.md
```

## Claude Code 用法

```bash
/plugin marketplace add https://github.com/wcpe/plugin-marketplaces.git
/plugin install sdd-skills@wcpe                       # 装 SDD 规格驱动开发技能集
/plugin install mc-testkit@wcpe                       # 装 mc-testkit E2E / serve 对接
/plugin install privacy-guard@wcpe                    # 装隐私/敏感数据检测工具
/plugin install security-scan@wcpe                    # 装分层代码安全扫描与修复闭环
/plugin install easy-query@wcpe                       # 装 EasyQuery ORM 开发技能
/plugin install calcite@wcpe                          # Minecraft 客户端验收
/plugin install browser-review@wcpe                   # 网页可视化验收
```

## Codex 用法

```bash
codex plugin marketplace add https://github.com/wcpe/plugin-marketplaces.git
codex plugin add browser-review@wcpe
```

已有 Git 市场时用 `codex plugin marketplace upgrade wcpe` 刷新索引。其他插件可在 Codex 插件界面安装，也可以将命令中的 `browser-review` 换成下表中的 Codex 插件名。

## Claude Code 收录的插件

| 插件 | 仓库 | 内容 |
|---|---|---|
| `sdd-skills` | [wcpe/sdd-skills](https://github.com/wcpe/sdd-skills) | 18 个 SDD 技能（2 脚手架 + 16 迭代工作流），纯技能包 |
| `mc-testkit` | [wcpe/mc-testkit-skill](https://github.com/wcpe/mc-testkit-skill) | mc-testkit E2E 编排 + serve 持久手测：1 技能 + 3 命令 + 护栏 hook + MCP |
| `privacy-guard` | [wcpe/privacy-guard-skill](https://github.com/wcpe/privacy-guard-skill) | 隐私/敏感数据检测：工作区与 git 历史扫描、脱敏分级报告、提交门护栏 hook + MCP |
| `security-scan` | [wcpe/security-scan-skill](https://github.com/wcpe/security-scan-skill) | 分层代码安全扫描与修复闭环：L1/L2/L3/全量四模式，规则预筛 + 模型验证污点链路，产出带证据的 findings 与 HTML 报告，确认后修复并复扫 |
| `easy-query` | [wcpe/easy-query-skill](https://github.com/wcpe/easy-query-skill) | EasyQuery ORM 技能：Java/Kotlin/Spring Boot 的实体映射、代理 DSL 查询、分页、写入、事务、关系查询、拦截器、类型映射与测试 |
| `calcite` | [wcpe/calcite-skill](https://github.com/wcpe/calcite-skill) | Minecraft 客户端操作、探针调试和真机可视化验收 |
| `browser-review` | [wcpe/web-review](https://github.com/wcpe/web-review) | Playwright 与 Chrome DevTools MCP 网页验收、录屏、截图与回放卡片 |

## Codex 收录的插件

| 插件 | 源码仓库 | 内容 |
|---|---|---|
| `sdd-skills` | [wcpe/sdd-skills](https://github.com/wcpe/sdd-skills) | SDD 规格驱动开发技能集：18 个 workflow skills、Codex 展示元数据、workflow skill cards、MCP 漂移审计工具。 |
| `mc-testkit-skill` | [wcpe/mc-testkit-skill](https://github.com/wcpe/mc-testkit-skill) | mc-testkit E2E 编排与 serve 持久手测：技能、只读 MCP、Codex 展示元数据、内置模板资产。 |
| `privacy-guard` | [wcpe/privacy-guard-skill](https://github.com/wcpe/privacy-guard-skill) | 隐私/敏感数据检测：工作区与 git 历史扫描、脱敏分级报告、修复指引。 |
| `security-scan` | [wcpe/security-scan-skill](https://github.com/wcpe/security-scan-skill) | 分层代码安全扫描与修复闭环：L1/L2/L3/全量四模式，规则预筛 + 模型验证污点链路，产出带证据的 findings 与 HTML 报告，确认后修复并复扫。 |
| `easy-query` | [wcpe/easy-query-skill](https://github.com/wcpe/easy-query-skill) | EasyQuery ORM 技能：覆盖 Java、Kotlin（KSP）与 Spring Boot 的实体、代理 DSL 查询、分页、事务、关系查询、拦截器、类型映射与测试。 |
| `calcite` | [wcpe/calcite-skill](https://github.com/wcpe/calcite-skill) | Minecraft 客户端操作、探针调试和真机可视化验收 |
| `browser-review` | [wcpe/web-review](https://github.com/wcpe/web-review) | Playwright 与 Chrome DevTools MCP 网页验收、录屏、截图与回放卡片 |

Web Review 从 0.5.1 起和 Calcite 一样直接从仓库根目录安装。已安装旧版的用户请先刷新市场索引，再更新 `browser-review@wcpe`。插件名、技能和 MCP 工具名保持不变。

## 加新 Claude Code 插件

往 `.claude-plugin/marketplace.json` 的 `plugins` 数组加一项，`source` 用**显式 HTTPS**：

```json
{ "source": "url", "url": "https://github.com/wcpe/<repo>.git" }
```

插件代码不进本仓库。

## 加新 Codex 插件

在 `.agents/plugins/marketplace.json` 的 `plugins` 数组中添加对应条目。插件在 GitHub 仓库根目录时使用：

```json
{
  "name": "plugin-name",
  "source": {
    "source": "url",
    "url": "https://github.com/wcpe/plugin-name.git"
  },
  "policy": {
    "installation": "AVAILABLE",
    "authentication": "ON_INSTALL"
  },
  "category": "Productivity"
}
```

## Claude Code 团队自动分发

在**消费方仓库**的 `.claude/settings.json` 里声明，clone 的人自动装上：

```jsonc
{
  "extraKnownMarketplaces": {
    "wcpe": { "source": { "source": "github", "repo": "wcpe/plugin-marketplaces" } }
  },
  "enabledPlugins": {
    "sdd-skills@wcpe": true,
    "mc-testkit@wcpe": true,
    "privacy-guard@wcpe": true,
    "security-scan@wcpe": true,
    "easy-query@wcpe": true,
    "calcite@wcpe": true,
    "browser-review@wcpe": true
  }
}
```

> 跨仓库插件的 `source` 用 `{ "source": "url", "url": "https://….git" }`（显式 HTTPS，已对照可用市场 superpowers-marketplace 验证）。**别用** `{ "source": "github", "repo": "…" }`——该形式会走 SSH 克隆（`git@github.com:`），没配 GitHub SSH 主机密钥 / 账号密钥的机器会报 `Host key verification failed`。
