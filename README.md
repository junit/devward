# DevWard

给 macOS 开发者用的本机安全工具。它帮你做三件事：

- **给 AI 编程工具的 MCP 套上沙箱**：Cursor、Claude Code、Windsurf 等工具启动的本地 MCP 只能访问指定的项目目录和域名，读不到 `~/.ssh`、浏览器钱包等隐私目录。
- **收好 `.env` 里的明文密钥**：扫描散落的 `.env`，迁入 macOS 钥匙串，运行时再按需注入。
- **安全试跑陌生项目**：先静态扫描仓库，不执行任何代码；再把 `npm install` 等命令放进沙箱运行。

扫描在本机完成，不需要注册账号。

> **这是 Beta 版，没有 Apple 开发者签名，也没有经过公证。** 首次打开需要手动放行，步骤见下文。这个仓库只提供安装包和说明，暂不公开源码。

## 系统要求

- Apple 芯片的 Mac（M1 及以后），不支持 Intel 机型
- macOS 13 或更高版本。目前只在 macOS 15 上实测过，13 和 14 尚未验证

## 安装

1. 到 [Releases](https://github.com/junit/devward/releases) 页面下载 `DevWard-<版本>-arm64.dmg`。
2. 可选但建议：把同名的 `.sha256` 文件下载到同一目录，核对安装包没有损坏或被替换。显示 `OK` 即可。

   ```bash
   cd ~/Downloads && shasum -a 256 -c DevWard-*-arm64.dmg.sha256
   ```

3. 打开 DMG，**把 DevWard 拖到“应用程序”文件夹**。不要直接在 DMG 里运行。
4. 从“应用程序”打开 DevWard。macOS 会提示无法验证，点“完成”，不要点“移到废纸篓”。
5. 打开“系统设置 → 隐私与安全性”，向下滚动，点 DevWard 旁边的“仍要打开”，再确认一次。以后就能正常打开了。

手动放行意味着跳过 Apple 对这个 App 的检查，请只对从本仓库下载、并核对过校验值的安装包这样做。Apple 的说明见[在 Mac 上安全地打开 App](https://support.apple.com/zh-cn/102445)。

## 开始使用

打开后首页会直接给出本机体检结果，不需要启动后台护盾。想要实时监控时，再点首页的“开启实时护盾”。

需要在终端里用 `devward` 命令时，先把它加入 PATH，然后重新打开终端：

```bash
echo 'export PATH="/Applications/DevWard.app/Contents/MacOS:$PATH"' >> ~/.zprofile
```

常用命令：

```bash
devward check                                                  # 本机体检，只读
devward scan ./some-repo                                       # 静态扫描仓库，不执行代码
devward run --allow-domain registry.npmjs.org -- npm install   # 在沙箱里安装依赖
devward mcp scan                                               # 查看各 AI 工具的 MCP 配置
devward mcp wrap ~/.cursor/mcp.json --auto-domains             # 给 MCP 套上沙箱
devward mcp unwrap ~/.cursor/mcp.json                          # 还原
```

## 已知限制

- 沙箱支持系统自带、Homebrew，以及 nvm、pyenv、cargo 等常见版本管理器的默认安装位置。装在其他位置的工具在沙箱里无法运行。
- 沙箱内读不到 `~/.npmrc`、`~/.gitconfig` 等用户级配置，所以那里的镜像源和令牌不生效。镜像源可以写进项目内的 `.npmrc`，再用 `--allow-domain` 放行对应域名。
- 沙箱里的开发服务器如果绑定 `0.0.0.0`，同一局域网的设备也能访问。请让它绑定 `127.0.0.1`。
- 开着 Clash 等代理的 fake-ip 模式时，域名由代理解析，DevWard 无法检查它的真实地址是否在内网。
- 界面偶尔可能在切到前台时退出。测试中打开偏好设置时遇到过一次（macOS 15.8.4），未能稳定复现，重新打开即可。遇到时欢迎附上崩溃报告反馈。
- 还没有自动更新，也没有官方规则订阅源。新版本请到 Releases 页面下载。

## 卸载

1. 如果给 MCP 套过沙箱，先对每个配置文件运行 `devward mcp unwrap <配置文件>`，否则删除 App 后这些 MCP 无法启动。当时用了 `--migrate-secrets` 的，加上 `--restore-secrets`。
2. 装过终端钩子或 PATH 垫片的，先运行 `devward hook uninstall` 和 `devward shim uninstall`。
3. 开过管理员模式的，先在设置里切回普通用户模式。然后关闭“开机登录时自动启动后台护盾”。退出 DevWard 时，选择“退出并停止护盾”。
4. 把“应用程序”里的 DevWard 移到废纸篓。
5. 想清除本地数据，再删除 `~/Library/Application Support/DevWard`、`~/Library/Logs/DevWard` 和 `~/.devward`。取证文件和项目快照也在其中，删除后无法恢复。
6. 护盾会放两个诱饵文件来发现窃密程序：`~/.env.production.canary` 和 `~/.ssh/id_ed25519_prod_canary`。它们不含真实密钥，可以删除。迁入钥匙串的密钥不会自动删除，可在“钥匙串访问”中搜索 `io.devward.secrets`。

## 反馈

请到 [Issues](https://github.com/junit/devward/issues) 提交，附上 macOS 版本、`devward --version` 的输出和复现步骤。日志里可能有项目路径或密钥，粘贴前请先检查。

## 使用许可

DevWard 可以免费下载和使用，包括在工作中使用。目前暂不开源，保留其他权利，请不要修改后再分发。需要分享时，请直接给出本页链接。

安装包里的第三方开源组件遵循各自的许可证，全文见 `DevWard.app/Contents/Resources/THIRD-PARTY-NOTICES.txt`。
