# hadolint for TerraMaster TOS

在终端使用 hadolint 检查 Dockerfile 中的常见错误。上游开发者为 The Hadolint developers，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-hadolint/releases)

进入包含 Dockerfile 的项目目录，运行检查并按输出中的规则编号定位问题。

```sh
hadolint Dockerfile
```

## 隐私与来源

示例只读取 Dockerfile 并输出诊断。分享检查结果前留意其中的文件路径和构建指令。

可以通过应用中心卸载命令。TOS 安装包按 soarpkgs 版本清单校验上游 Linux 可执行文件的 SHA-256，并随包提供许可证。 [上游项目](https://github.com/hadolint/hadolint) · [对应版本源码](https://github.com/hadolint/hadolint/tree/v2.15.1) · [下载对应版本源码](https://github.com/hadolint/hadolint/archive/refs/tags/v2.15.1.tar.gz)
