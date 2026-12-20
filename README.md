# WorkDaddy 冰蓝版 (bl-v2.0.5)

WorkBuddy / CodeBuddy 桌面端增强助手社区维护分支，基于 Ghost64847/WorkDaddy 1.4.1 修复构建。

- 品牌：WorkDaddy / WorkDaddy AI / CodeDaddy CN / CodeDaddy（「冰蓝」仅为版本号）
- 当前版本：冰蓝V2.0.5，英文版本串 `bl-v2.0.5`
- 安装包下载：GitHub Releases https://github.com/wanxiangsucai/WorkDaddy/releases/tag/bl-v2.0.5

## 本版修复

- 修复切号后必须多点一次才能生效：切换成功后**自动重启 WorkBuddy 客户端**，左下角账号随之更新，无需再点「立即重启」确认（自动重启失败时才退回弹窗，并提示手动重启）。
- 修复一键重启永远失败并报「重启失败：客户端未在运行，无需重启」：Windows 实际运行的渲染进程是 `WorkBuddy-app.exe`，而进程名配置里只有启动器 `WorkBuddy.exe`，导致客户端进程探测永远匹配不到。现在两个名字都纳入匹配，目标配置里的进程名也不再覆盖 profile 默认值。
- 修复「点了切换账号完全没反应」：会话同步任务长期持锁时 `/api/switch` 会被整体拒绝（返回「会话同步尚未完成，请稍后切换账号」）。根因是账号身份歧义（个人版与企业版共用官方会话 UID）让会话复制 worker 反复抛错重试，锁一直不释放；同时一个歧义账号会让全部账号的官方定时任务同步一起失败。现在歧义账号在会话复制与官方同步路径上按「跳过」处理，账号切换改为「先等待同步收尾，超时后丢弃排队任务并优先放行」，不再无限期拒绝。切换等待期间界面会提示「正在等待会话同步收尾」。
- 承袭 2.0.4：修复切换账号时弹出「需要重启 WorkBuddy」弹窗抛 `ReferenceError: t is not defined`、进而被误报为红色「切换失败: t is not defined」的问题：`showSwitchRestartModal()` 作用域内没有定义翻译函数 `t`，改为弹窗内局部安全翻译函数，重启弹窗与「立即重启」按钮现在可正常显示与工作。
- 承袭 2.0.3：修复切换账号成功后仍弹红色「切换失败: 个人版与企业版共用官方会话 UID，无法可靠区分会话归属」的误报：登录文件写入成功后再发生的会话归属歧义属于非致命安全保护，现在降级为黄色警告（提示会话/定时任务同步已跳过，账号切换与备份正常）；`/api/switch` 返回 200 + `syncWarning`，前端不再误报切换失败。
- 承袭 2.0.2：自动更新下载加入多源回退——GitHub CDN 连接超时 / 断连 / 校验失败时自动切到 Gitee 镜像；连接 15s、响应空闲 30s 超时即切下一源，成功源记为粘性优先。修复 GitHub `connect ETIMEDOUT` 导致更新卡死的问题。
- 承袭 2.0.1：修复 WorkBuddy 5.13+ 切换账号成功后误报「切换失败: t is not defined」的问题（账号面板 render 作用域内调用了未定义的翻译函数 `t`）。
- 承袭 2.0.0：账号面板 `LOGOUT_SVG` 未定义导致右侧机器人按钮点击无反应
- 承袭 2.0.0：账号卡片 `CREDIT_ICON` 未定义导致统计正常但账号列表空白
- 承袭 2.0.0：账号列表空时强制重建卡片的防御
- 承袭 2.0.0：更新解析兼容 `bl-v` 前缀 tag 与资产名

## 构建

要求 Node.js >= 22、Git Bash、Inno Setup 6、Python、Go 1.24+。
运行仓库内的 `scripts/build-win-release.ps1` 总构建脚本（传 `-Version bl-v2.0.5` 与 Git Bash 路径），产物输出到 `release/windows/`。
