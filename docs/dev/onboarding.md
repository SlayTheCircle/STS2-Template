# 新角色从哪里开始

以下示例用 `STS2-NewChar` 表示新仓，替换为实际的 `STS2-<PascalName>`。两个入口都在本机建立独立角色仓。立项时即可开发，GitHub 仓库的创建时间和可见性由维护者决定。

## 1. 建仓与派生

**从组织工作区根目录开始**，直接把公开模板克隆到新的角色目录。

```bash
git clone --branch main --single-branch --origin upstream https://github.com/SlayTheCircle/STS2-Template.git STS2-NewChar && cd STS2-NewChar
```

**已经执行 `mkdir ./STS2-NewChar && cd ./STS2-NewChar`**，在这个空目录里执行下面一条命令。末尾的点表示把模板放进当前目录。本入口也适用于没有组织工作区的独立开发者。

```bash
git clone --branch main --single-branch --origin upstream https://github.com/SlayTheCircle/STS2-Template.git .
```

**两个入口在这里汇合。** 克隆成功后，在刚克隆的角色目录运行下面的命令，将中文名、英文名和简介换成本角色的内容。`--fresh-git` 会在派生检查通过后重新初始化这个克隆的 Git 历史，源码来源记在 `.template-origin`。已经通过 GitHub **Use this template** 创建了自己的仓库时，请在新仓的干净克隆中执行同一初始化命令并省略 `--fresh-git`，以保留自己的历史和远程。

```bash
scripts/init-mod.sh STS2-NewChar NewChar --cn-name '新角色' --name 'New Character' --summary '角色玩法简介' --fresh-git
git config core.hooksPath .githooks
./scripts/check.sh --source-only
```

外部维护者在初始化命令中追加 `--repo Owner/Repository`，用于 README 与工坊的发行来源。初始化完成后应能看到本角色的清单、命名空间、私有导航和以 `Unreleased` 开始的 CHANGELOG。日常开发直接从本角色的 AGENTS.md 和 STATUS.md 继续。源码 ZIP 使用者也可在解压目录执行 `git init -b main`、`git add -A`，再按上面流程初始化。

## 2. 可选的私有输入 CI

本机开发先完成第 3、4 节。需要 GitHub 构建草稿发行时配置以下输入。

1. 构建输入仓提供 [targets.json](../../scripts/release/targets.json) 中 stable、beta 对应的 `game-refs/<版本>/` 和完整 `RitsuLib/`。
2. Actions variable `BUILD_INPUTS_REPO` 设置为输入仓的 `Owner/Repository`。`REFS_TOKEN` secret 对输入仓和美术仓具有只读权限。源码 CI 可独立运行。
3. 美术仓默认名为当前 GitHub 仓库名加 `-art`，可用 variable `ART_REPO` 覆盖。

## 3. 登记设计与美术

将角色的原案、卡表和母版位置登记在派生后生成的 `local_dev/workspace.md`。组织内美术母版由角色自己的私有美术仓持有；手工交付按实际目录映射。根据[内容开发 SOP](content-sop.md)建立公开设计摘要、花名册、机制断言和素材槽。将设计者尚未裁定的内容写在私有记录里。

## 4. 接入本机环境

**在组织工作区内**，从角色目录执行以下命令。即使最初从空角色目录入场，也使用同一个入口。

```bash
python3 ../.github/maintenance/workspace.py attach .
./scripts/doctor.sh
```

`attach` 在忽略的 `.local-dev.env` 中接入共享 SDK、Godot、编译引用与 RitsuLib。保留它写入的 `source` 行，将本角色的 `ART_SOURCE_DIR` 追加到同一文件。已有共享引用可直接用于两版构建。

**在独立目录、没有上述工作区工具时**，仅在配置尚不存在时创建本机配置。

```bash
test -f .local-dev.env || cp .local-dev.env.example .local-dev.env
```

按[贡献指南](../../CONTRIBUTING.md)填写 SDK、Godot、RitsuLib 和母版位置。已有编译引用可通过 `GAME_REFS_DIR`、`MOD_GAME_REFS_*` 和 `MOD_LOADER_GAME_REFS` 指定。需要从合法安装提取引用时，对每个目标设置对应的 `GAME_DIR`、`GAME_REFS_DIR` 和 `RITSULIB_TARGET`，然后运行 `./scripts/restore-refs.sh`。实际路径始终放在私有配置。

**首次构建**从 DLL 开始。按[素材规范](assets.md)填好母版映射后，依次生成素材和运行完整检查。

```bash
./scripts/build.sh --dll-only
./scripts/prep-art.sh
./scripts/check.sh --full
```

## 5. 实机验收与首次发行

1. 用 [SpireStage 验收步骤](testing.md#spirestage)在实际支持的每个游戏分支验证新角色能选、能开局、能进入战斗，并记录至少一个角色机制的预期和实测值。
2. 在 CHANGELOG 中把本角色的 `Unreleased` 内容整理成与清单一致的 `## [版本]` 段，填写双语工坊摘要和 `docs/workshop/profile.json`。工坊长期简介的固定文字、封面及物品配置见[发行入口](../workshop/README.md)。
3. 运行 `MOD_PACKAGE_CHANNEL=release bash scripts/package.sh`，用 `python3 scripts/release/release.py v0.1.0` 预览对应版本。核对两个平铺 ZIP、工坊 ZIP、哈希及双端文案。实际上传按维护者授权执行，任务结束按[本地文件保留约定](storage.md)清理。

## 6. 模板回流

模板修了通用 bug 时，对照 `.template-origin` 的版本、`snapshotCommit` 与 `snapshotDigest` 同步。Commit 是派生前快照所在仓库的提交；GitHub Use this template 可能生成新历史，不能冒充上游提交。Digest 是派生前受跟踪文件名与内容的 SHA-256，可比对准确快照；无历史 ZIP 的 commit 为 null。回流提交注明来源，反向经验同样整理回模板。

上游模板采用[单快照历史策略](workflow.md#模板仓历史策略)，main 覆盖更新后，旧 `snapshotCommit` 可能无法再从上游取得。派生时保留来源快照及 `.template-origin`，后续结合版本、`snapshotDigest` 和保留的快照比对具体文件变化，不依赖连续上游提交或共同祖先进行同步。派生 Mod 仓保留自己的正常开发历史；回流改动在模板侧经审阅与验证后纳入下一份单提交快照。
