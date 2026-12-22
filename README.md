# 依格云智能 AI 桌面端

本仓库发布 Windows 桌面端安装包、更新清单和版本说明。

新版工作台在软件内从阿里云 OSS 检查和下载更新，GitHub [Releases](https://github.com/xiaoasi-2023/yigeyun-workbench-releases/releases) 保存同字节的发行副本，兼容仍使用 GitHub 更新源的旧客户端。客户无需注册或登录 GitHub。

此前未配置更新源的安装包，需要手动覆盖安装一次启用自动更新的版本。之后软件会自动检查新版本，由用户确认下载和重启安装。升级沿用现有工作台数据目录。

每个版本包含安装程序、差分文件、更新清单和 SHA-256 校验文件，具体内容以该版本发行说明为准。当前安装包未签名。

可选插件由各自插件目录独立管理，本仓库只保存桌面发行文件。

## 发行维护

先将安装程序、差分文件、安装记录和 GitHub 用的更新清单上传到 OSS 固定版本目录，并匿名下载核对摘要。随后在 `releases/<版本>.json` 登记六个允许公开的附件、大小、SHA-256 和版本说明，一次提交只增加一份版本记录。

`Publish verified desktop release` 工作流读取该提交中的记录，只下载 `platform-saas-api/ai-workbench/desktop/<版本>/` 内的 HTTPS 文件，逐个核对大小及摘要。通过后完整上传 GitHub 草稿，再正式发布并设为 latest；不覆盖已有发行版，也不需要本机发布令牌。手动重试时选择已有版本记录；若已存在公开发行版，停止并核对，不覆盖资源。

GitHub 和 OSS 的公开附件均核验通过后，最后更新 OSS 的 `desktop/stable.yml`、`desktop/nightly.yml`；插件目录另行核对。清单使用 `Cache-Control: no-cache, max-age=0, must-revalidate`，覆盖后每次回读缓存头。历史版本文件保留。
