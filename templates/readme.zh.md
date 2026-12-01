# __MOD_ID__ · __CN_NAME__

[English](README.en.md)

《杀戮尖塔 2》的__CN_NAME__角色模组:__MOD_SUMMARY__。当前实现与限制见 [STATUS.md](STATUS.md)。

游戏支持仅跟随官方稳定版与 Beta 分支各自的最新版，不为旧版本提供 LTS 或持续兼容维护。支持政策见[版本与兼容约定](docs/dev/versioning.md)。

## 开发状态

本角色已建立开发骨架。首发前可从源码构建本地候选，当前实现与验收情况见 [STATUS.md](STATUS.md)。首次发行后，在这里补充工坊物品和安装说明。版本历史见 [GitHub Releases](https://github.com/__REPO__/releases)。

## 开发

前置:Bash、Python 3.11+、由 `global.json` 选择的 .NET SDK。完整素材构建还需要 Godot 4.5.1 标准版及本地美术。游戏引用来自贡献者自己安装的对应游戏分支;RitsuLib 需要完整的 `compat/`、`shared/` 和 `RitsuLib.References.props`。

组织工作区从本仓目录运行 `python3 ../.github/maintenance/workspace.py attach .`，在生成的私有配置中追加本角色的 `ART_SOURCE_DIR`。独立检出首次配置环境时运行 `test -f .local-dev.env || cp .local-dev.env.example .local-dev.env`，按[新仓上手](docs/dev/onboarding.md)填写引用和工具路径。

```bash
./scripts/check.sh --source-only
./scripts/build.sh --dll-only
```

详细配置、平台范围和构建步骤见[贡献指南](CONTRIBUTING.md)及[构建管线](docs/dev/pipeline.md)。本地开发工作区存在时,先阅读私有入口 `local_dev/README.md`。

## 文档

- [文档导航](docs/README.md) · [开发规范](docs/dev/README.md) · [设计资料](docs/design/README.md) · [技术历史](docs/history/README.md) · [变更记录](CHANGELOG.md) · [路线图](docs/roadmap.md)
- 社区文件:[行为准则](CODE_OF_CONDUCT.md)、[安全策略](SECURITY.md)、[获取帮助](SUPPORT.md)、[贡献署名](CREDITS.md)。

## 许可与素材

原创软件采用 [MIT](LICENSE),具体范围见[许可说明](LICENSING.md)和[第三方说明](THIRD_PARTY_NOTICES.md)。美术母版由本 Mod 自行提供并确认授权范围，可使用自己的本地目录或私有美术仓,不随源码仓公开,也不使用 Git LFS。

本仓库由 [STS2-Template](https://github.com/SlayTheCircle/STS2-Template) 派生。
