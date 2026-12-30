# wcpe — Plugin Marketplaces

WCPE 插件市场为 **Claude Code** 和 **OpenAI Codex** 提供插件索引。Claude Code 市场 1.5.0 收录 8 个插件，Codex 市场收录 9 个插件。插件版本由各插件仓库的清单提供。

从 0.4.0 起，`browser-review@wcpe` 自带录屏、播放器和 MCP 服务，安装插件即可使用，无需全局安装 CLI。宿主需能运行 Node.js 22.12+。首次采集会复用本机工具，缺少兼容组件时需要 npm 和网络。详见 [Web Review 安装说明](https://github.com/wcpe/web-review#安装)。

## 运行依赖

SDD、mc-testkit、privacy-guard、security-scan 和 EasyQuery 不再注册 Node MCP 或自动工具钩子。原工具入口迁至各技能目录下的 Python 脚本。独立写入客户端设置的旧 MCP 配置需单独清理。mc-testkit 的真实机器人运行依赖仍由具体测试工程决定。

Calcite 和 Web Review 继续提供客户端及浏览器驱动，保留所需 MCP。

`serverprobe-debug-skill` 只在需要时访问已授权的服务端 ServerProbe。安装技能不会部署探针、连接服务器或注册本地 MCP 和 Hook。基础状态查询可选用 Python 3.9+ 标准库。

`mcbot-skill` 仅在 Codex 市场收录。运行机器人需另备 [mcbot](https://github.com/wcpe/mcbot)，可用 Python 3.9+ 标准库离线检查版本和 IPC 握手。插件不会自动连接服务器或注册 MCP 和 Hook。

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
/plugin install serverprobe-debug-skill@wcpe          # Minecraft 服务器诊断
```

## Codex 用法

```bash
codex plugin marketplace add https://github.com/wcpe/plugin-marketplaces.git
codex plugin add browser-review@wcpe
codex plugin add serverprobe-debug-skill@wcpe
codex plugin add mcbot-skill@wcpe
```

已有 Git 市场时用 `codex plugin marketplace upgrade wcpe` 刷新索引。其他插件可在 Codex 插件界面安装，也可以将命令中的 `browser-review` 换成下表中的 Codex 插件名。

## Claude Code 收录的插件

| 插件 | 仓库 | 内容 |
|---|---|---|
| `sdd-skills` | [wcpe/sdd-skills](https://github.com/wcpe/sdd-skills) | 20 个规格驱动开发技能和按需检查脚本，覆盖漂移审计、文档同步、ADR 与提交信息。 |
| `mc-testkit` | [wcpe/mc-testkit-skill](https://github.com/wcpe/mc-testkit-skill) | Minecraft 真服验收与手工测试指南，支持按需列出 Gradle 任务、读取测试结果、定位模板和检查契约。 |
| `privacy-guard` | [wcpe/privacy-guard-skill](https://github.com/wcpe/privacy-guard-skill) | 按需扫描工作区、暂存区和 Git 历史，提供脱敏报告与可选的原生 Git 提交检查。 |
| `security-scan` | [wcpe/security-scan-skill](https://github.com/wcpe/security-scan-skill) | 按需执行代码安全预筛、L1 快检、规则查询和暂存检查，支持分层审查及报告。 |
| `easy-query` | [wcpe/easy-query-skill](https://github.com/wcpe/easy-query-skill) | EasyQuery 开发指南、文档检索、项目识别和按需代码检查。 |
| `calcite` | [wcpe/calcite-skill](https://github.com/wcpe/calcite-skill) | Minecraft 客户端操作、探针调试和真机可视化验收 |
| `browser-review` | [wcpe/web-review](https://github.com/wcpe/web-review) | Playwright 与 Chrome DevTools MCP 网页验收、录屏、截图与回放卡片 |
| `serverprobe-debug-skill` | [wcpe/serverprobe-debug-skill](https://github.com/wcpe/serverprobe-debug-skill) | 按需诊断 Minecraft 服务器的 TPS、GC、线程及插件异常 |

## Codex 收录的插件

| 插件 | 源码仓库 | 内容 |
|---|---|---|
| `sdd-skills` | [wcpe/sdd-skills](https://github.com/wcpe/sdd-skills) | 20 个规格驱动开发技能和按需检查脚本，覆盖漂移审计、文档同步、ADR 与提交信息。 |
| `mc-testkit-skill` | [wcpe/mc-testkit-skill](https://github.com/wcpe/mc-testkit-skill) | Minecraft 真服验收与手工测试指南，支持按需列出 Gradle 任务、读取测试结果、定位模板和检查契约。 |
| `mcbot-skill` | [wcpe/mcbot-skill](https://github.com/wcpe/mcbot-skill) | Minecraft 无头客户端离线预检、测试服登录、IPC 动作编排与结果判读 |
| `privacy-guard` | [wcpe/privacy-guard-skill](https://github.com/wcpe/privacy-guard-skill) | 按需扫描工作区、暂存区和 Git 历史，提供脱敏报告与可选的原生 Git 提交检查。 |
| `security-scan` | [wcpe/security-scan-skill](https://github.com/wcpe/security-scan-skill) | 按需执行代码安全预筛、L1 快检、规则查询和暂存检查，支持分层审查及报告。 |
| `easy-query` | [wcpe/easy-query-skill](https://github.com/wcpe/easy-query-skill) | EasyQuery 开发指南、文档检索、项目识别和按需代码检查。 |
| `calcite` | [wcpe/calcite-skill](https://github.com/wcpe/calcite-skill) | Minecraft 客户端操作、探针调试和真机可视化验收 |
| `browser-review` | [wcpe/web-review](https://github.com/wcpe/web-review) | Playwright 与 Chrome DevTools MCP 网页验收、录屏、截图与回放卡片 |
| `serverprobe-debug-skill` | [wcpe/serverprobe-debug-skill](https://github.com/wcpe/serverprobe-debug-skill) | 按需诊断 Minecraft 服务器的 TPS、GC、线程及插件异常 |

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
    "browser-review@wcpe": true,
    "serverprobe-debug-skill@wcpe": true
  }
}
```

> 跨仓库插件的 `source` 用 `{ "source": "url", "url": "https://….git" }`（显式 HTTPS，已对照可用市场 superpowers-marketplace 验证）。**别用** `{ "source": "github", "repo": "…" }`——该形式会走 SSH 克隆（`git@github.com:`），没配 GitHub SSH 主机密钥 / 账号密钥的机器会报 `Host key verification failed`。
