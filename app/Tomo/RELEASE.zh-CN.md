# Tomo 发布脚本说明

本文档说明如何使用 `release_app.sh` 交互式完成 macOS App 打包和 GitHub Release 发布。

## 脚本位置

```bash
app/Tomo/release_app.sh
```

## 发布顺序

脚本会按下面顺序执行：

1. 检查本机依赖命令。
2. 检查 GitHub CLI 登录状态。
3. 如果未登录，启动 `gh auth login` 的交互式网页登录授权。
4. 授权完成后，检查 Git 工作区是否干净。
5. 提示输入本次发布版本号。
6. 提示输入 build number。
7. 写入 `Resources/Info.plist` 的版本号。
8. 执行 `package_app.sh`，重新生成 `.app`、`.zip` 和 `.dmg`。
9. 挂载 DMG，验证其中包含 `Tomo.app` 和 `Applications` 快捷方式。
10. 如版本文件有变化，自动提交 `Release <version>`。
11. 推送当前分支。
12. 创建并推送 `v<version>` tag。
13. 创建或更新 GitHub Release。
14. 上传本次新生成的 DMG 和 ZIP。

注意：脚本一定会先完成授权检查，再询问版本号；输入版本号之后才会开始打包发布流程。

## 使用方法

在仓库根目录运行：

```bash
cd app/Tomo
./release_app.sh
```

或者从任意目录运行：

```bash
cd app/Tomo
./release_app.sh
```

默认会完成打包、提交版本号、推送分支和 tag，并自动上传 GitHub Release。

只想构建和推送 tag、不在 GitHub 创建 Release 时：

```bash
./release_app.sh --no-publish
```

结束后会打印手动上传的网址、说明文本和产物路径。只上传已有产物、不重新构建时：

```bash
./release_app.sh --publish-only
```

## 前置依赖

脚本需要以下命令：

- `swift`
- `hdiutil`
- `codesign`
- `gh`

其中 `hdiutil` 和 `codesign` 是 macOS 自带命令。

## GitHub 授权

脚本启动后会先执行：

```bash
gh auth status
```

如果尚未登录，会自动进入：

```bash
gh auth login --hostname github.com --git-protocol ssh --skip-ssh-key --web
```

你只需要按终端提示复制验证码，并在浏览器中完成 GitHub 授权。

授权完成后，脚本才会继续询问版本号。

## 版本号输入

授权检查完成后，脚本会显示当前 `Info.plist` 中的版本，并提供版本更新方式：

```text
当前版本：0.1.0 (1)
请选择版本更新方式：
  1) 修复更新：0.1.0 -> 0.1.1
  2) 小版本更新：0.1.0 -> 0.2.0
  3) 大版本更新：0.1.0 -> 1.0.0
  4) 手动输入版本号
  5) 保持当前版本 (重新打包/覆盖远端 Release)：0.1.0
请输入选项 [1-5]（默认 1）：
```

推荐含义：

- 修复更新：只递增 patch，例如 `0.1.0 -> 0.1.1`
- 小版本更新：递增 minor，并把 patch 归零，例如 `0.1.0 -> 0.2.0`
- 大版本更新：递增 major，并把 minor/patch 归零，例如 `0.1.0 -> 1.0.0`
- 手动输入：自行填写完整版本号
- 保持当前版本：沿用当前版本号重新打包，用于覆盖已有的远端 Release

版本号格式必须类似：

```text
0.1.1
1.0.0
```

build number 必须是整数。默认值会在当前 build number 基础上加 1。

## 打包产物

脚本会重新运行 `package_app.sh`，并生成：

```text
app/Tomo/dist/Tomo-<version>.dmg
app/Tomo/dist/Tomo-<version>.zip
```

DMG 内容包括：

- `Tomo.app`
- `Applications` 快捷方式

## GitHub Release 行为

脚本会使用 tag：

```text
v<version>
```

例如版本 `0.1.1` 对应：

```text
v0.1.1
```

默认会自动上传。如果 Release 不存在，脚本会创建新的 GitHub Release。

如果 Release 已存在，脚本会询问是否覆盖上传 DMG/ZIP，并更新 release notes。

使用 `--no-publish` 时不会上传：分支和 tag 仍会推送，脚本最后打印手动发布指引。

## Release Notes

脚本会自动生成 release notes，包含：

- DMG 下载说明
- ZIP 下载说明
- ad-hoc 签名说明

## 注意事项

发布前工作区必须是干净的。如果存在未提交改动，脚本会停止。这样可以避免把错误的代码状态打进 release tag。

当前 App 使用 ad-hoc 签名，没有做 Apple notarization。因此首次打开时，macOS 可能需要用户在系统设置中手动允许。

## 常见问题

### 提示 `缺少命令：gh`

安装 GitHub CLI：

```bash
brew install gh
```

### GitHub 授权失败

重新运行脚本即可。脚本会在版本输入前再次检查授权状态。

### tag 已存在但不指向当前提交

脚本会停止。这通常说明你正在尝试复用一个已经发布过的版本号，但当前代码已经变化。

解决方式：

1. 使用新的版本号发布。
2. 或者手动检查 tag 指向，确认后再处理。

### DMG 验证失败

脚本会挂载 DMG 并检查内容。如果失败，说明打包产物不完整，需要先修复 `package_app.sh` 或构建问题。
