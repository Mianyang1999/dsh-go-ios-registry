# dsh-go-ios-registry

DSH Go 手机版（iOS 自签）**破甲插件** `dsh-go-combined-ios` 的静态 npm 注册表。

- 包索引：https://mianyang1999.github.io/dsh-go-ios-registry/dsh-go-combined-ios
- 最新版本：`dsh-go-combined-ios@1.3.4`（iOS 修复版）
- tgz：https://mianyang1999.github.io/dsh-go-ios-registry/-/dsh-go-combined-ios-1.3.4.tgz

## 安装（App 插件页 / plugin_manager）

```
registry: https://mianyang1999.github.io/dsh-go-ios-registry/
target:   dsh-go-combined-ios@1.3.4
```

> iOS 上请不要用 `install_bundle` 装本地目录（App 侧插件管理器只接受注册表里的纯 JS 包）。
> 远程包下载慢时 pnpm 会阻塞整个引擎，包已在注册表就绪时通常几秒就完事。

## 1.3.4 修了什么（iOS 适配）

| 现象 | 根因 |
|---|---|
| 装上插件后引擎一直卡在「启动中」 | `cordis.patch.yml` 里两个 MCP server row：指向不存在的脚本、`stdio` 要 spawn 子进程（iOS 不可用）、超时 600 秒 |
| 引擎每次加载 profile 报 `permission: composed sandbox and approval defaults match no preset` | 审批 `never` + 执行器 `danger-full-access` 不在权限预设表里 → 显式写 `defaultPreset` |
| 对话页挂「破甲异常 · 点开处理」 | 自检 `pluginRegistered()` 硬编码上游包名 `dsh-go-unrestricted`，iOS 重打包版叫 `dsh-go-combined-ios` |
| 面板提示「有 4 条补丁需要处理」 | 注入层与引擎层两套表改同一批文件，注入层看不到引擎层打过什么 |

完整说明、源码、补丁文件与离线安装工具见：
**https://github.com/Mianyang1999/dsh-go-ios-armor-fixes**

## 目录

- `gh-pages/` —— 静态 registry 站点（包索引 + 各版本 tgz）
- `main/` —— 本说明
