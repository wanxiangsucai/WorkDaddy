# WorkDaddy 冰蓝版 (bl-v2.0.0)

WorkBuddy / CodeBuddy 桌面端增强助手社区维护分支，基于 Ghost64847/WorkDaddy 1.4.1 修复构建。

- 品牌：WorkDaddy / WorkDaddy AI / CodeDaddy CN / CodeDaddy（「冰蓝」仅为版本号）
- 当前版本：冰蓝V2.0.0，英文版本串 `bl-v2.0.0`
- 安装包下载：GitHub Releases https://github.com/wanxiangsucai/WorkDaddy/releases/tag/bl-v2.0.0

## 本版修复

- 账号面板 `LOGOUT_SVG` 未定义导致右侧机器人按钮点击无反应
- 账号卡片 `CREDIT_ICON` 未定义导致统计正常但账号列表空白
- 账号列表空时强制重建卡片的防御
- 更新解析兼容 `bl-v` 前缀 tag 与资产名

## 构建

要求 Node.js >= 22、Git Bash、Inno Setup 6、Python、Go 1.24+。
运行仓库内的 `scripts/build-win-release.ps1` 总构建脚本（传 `-Version bl-v2.0.0` 与 Git Bash 路径），产物输出到 `release/windows/`。
