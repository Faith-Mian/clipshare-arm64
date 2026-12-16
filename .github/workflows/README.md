# ClipShare 多平台构建工厂

放进任意（哪怕完全空的）GitHub 仓库即可使用。它通过 GitHub Actions 只读拉取作者的公开源码并构建发行版，因此**不需要你对作者仓库有任何写权限**；构建产物上传到**你自己的仓库**。

> 说明：作者仓库本身是全平台构建（含 macOS）。本工厂按你的要求只保留 **Windows / Android / iOS / Linux** 四个平台，可任意多选。

## 一、导入（约 1 分钟）

1. 打开你的空仓库 → `Settings` → `Actions` → `General` → 勾选 **Allow all actions and reusable workflows**（若尚未开启）。
2. 把本目录的 `.github/workflows/build-multiplatform.yml` 上传到你仓库的相同路径下：
   ```
   你的仓库/
   └── .github/
       └── workflows/
           └── build-multiplatform.yml
   ```
3. 提交后，顶部 `Actions` 标签页会出现 **「ClipShare 多平台构建工厂」**。

## 二、触发构建

进入该工作流 → 右侧 **Run workflow** → 按需填写：

| 输入项 | 说明 |
| --- | --- |
| `source_repo` | 源码仓库，默认 `aa2013/ClipShare` |
| `source_ref` | 分支或 tag，默认 `new-ui` |
| `build_windows` | 勾选构建 Windows（exe 安装包 + 便携 zip） |
| `build_android` | 勾选构建 Android（arm / arm64 / x64 三个 release APK） |
| `build_ios` | 勾选构建 iOS（无签名 ipa） |
| `build_linux` | 勾选构建 Linux（deb / rpm / AppImage） |
| `create_release` | 勾选则把本次所有产物发布到你自己仓库的 Release |

四个平台开关是**独立复选框**，任意勾选一个或多个；未勾选的自动跳过，某个平台失败也不影响其它平台。

## 三、拿产物

构建结束后，在本次运行的页面底部 **Artifacts** 处下载：

- `windows-build` — exe 安装包 + 便携版 zip
- `android-apk` — 三个分架构 APK
- `ios-nosign` — 无签名 ipa
- `linux-package` — deb / rpm / AppImage

若勾选了 `create_release`，会额外在你仓库的 **Releases** 生成一个带 tag 的发行版，可直接下载全部文件。

## 四、签名说明（重要）

- **Android**：默认在 CI 里生成一次性 keystore 完成构建，产物**可安装测试，但无法覆盖安装正式版**。如需正式签名，在你仓库 `Settings → Secrets and variables → Actions` 新建两个 Secret：
  - `ANDROID_KEY_PROPERTIES_BASE64`：`android/key.properties` 文件内容的 base64
  - `ANDROID_JKS_BASE64`：`android/app/clipshare.jks` 文件内容的 base64  
  配置后工作流会自动改用正式签名（生成命令：`base64 -w0 android/key.properties`）。

- **iOS**：采用无签名（`-no-codesign`）ipa，仅用于测试分发；正式上架需要 Apple 开发者证书与描述文件，本项目 CI 未提供。

- **Windows / Linux**：无需签名。

## 五、构建环境（与作者 CI 对齐）

- Flutter `3.50.3`（Dart 3.14.3）
- Windows: `windows-2022` + Inno Setup + fastforge
- Android: `ubuntu-latest` + JDK 17
- iOS: `macos-15`
- Linux: `ubuntu:22.04` 容器（满足 liblua 对 GLIBC ≥ 2.34 的要求）
