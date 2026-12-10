# BetterStage Replica Releases

本仓库为 **BetterStage Replica**（Apple Silicon macOS 菜单栏窗口管理器）的公开下载与签名更新发布渠道，仅存放安装包（GitHub Releases）与 Ed25519 签名更新清单（`updates/stable`、`updates/beta`），不包含应用源代码。

## 下载安装

前往 [Releases 页面](https://github.com/a258090211/bsreplica-releases/releases) 下载最新 Apple Silicon ZIP 安装包，解压后将 **BetterStageReplica.app** 移入「应用程序」即可使用（最低系统版本 macOS 14）。

## 应用内自动更新

从 **0.6.24** 起，应用默认直接从本公开仓库检查并下载签名更新，无需配置私有仓库令牌或登录 GitHub CLI。
