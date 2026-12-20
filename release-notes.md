# 冰蓝V2.0.5 (bl-v2.0.5)

Windows 四产品安装包与便携包。品牌为 WorkDaddy 系列；「冰蓝」为本版本中文版本号，英文版本串 bl-v2.0.5。

本版修复：
- 切号后不再需要多点一次：切换成功后自动重启 WorkBuddy 客户端，左下角账号随之更新，无需再点「立即重启」确认；只有自动重启失败时才退回弹窗并提示手动重启。为避免该自动重启能力被任意本地页面滥用，`/api/client/relaunch` 在带 `reason=account-switch` 时会校验「刚完成切换」（120 秒内）。
- 修复一键重启永远失败并报「重启失败：客户端未在运行，无需重启」。根因：Windows 上官方安装目录里同时有启动器 `WorkBuddy.exe` 与实际渲染进程 `WorkBuddy-app.exe`，而进程名配置只记录了启动器名，客户端进程探测永远匹配不到真实进程。现在两个名字都纳入匹配，且目标配置里的 `processNames` 改为与 profile 默认值合并而不是整体覆盖。
- 修复「点了切换账号完全没反应」的问题。会话同步任务长期持锁时 `/api/switch` 会被整体拒绝，返回「会话同步尚未完成，请稍后切换账号」，daemon 侧看不到任何切换记录。根因有两处：其一，账号身份歧义（个人版与企业版共用官方会话 UID）会让会话复制 worker 反复抛错重试，`sessionCopyLocks` 始终不释放；其二，`getAccountUids` 会遍历全部账号，只要有一个账号存在歧义，全部账号的官方定时任务同步都会一起失败。现在：会话复制遇到歧义账号改为按「跳过」处理而非抛错重试；官方同步改为跳过歧义账号；账号切换在同步忙碌时改为「先等待收尾（最多 4 秒），超时后丢弃排队中的任务并优先放行」，不再无限期拒绝。切换等待期间界面会提示「正在等待会话同步收尾…」。
- 承袭 2.0.4：修复切换账号时弹出「需要重启 WorkBuddy」弹窗抛 `ReferenceError: t is not defined`、进而被误报为红色「切换失败: t is not defined」的问题。根因：`showSwitchRestartModal()` 位于账号面板 render 作用域，内部 7 处 `t()` 翻译调用在该作用域未定义（此前 2.0.1 只修了「已同步定时任务」一处，遗漏整个弹窗）。现在弹窗内改用局部安全翻译函数（优先 `wbsTranslateString`，否则回退原文），重启弹窗与「立即重启」按钮可正常显示与工作。
- 承袭 2.0.3：修复账号切换成功后误报「切换失败: 个人版与企业版共用官方会话 UID，无法可靠区分会话归属」的问题。该歧义是安全保护（同一官方 UID 同时存在个人版与企业版身份时无法可靠判定会话归属），账号切换本身已成功、会话/定时任务同步被跳过。现在 `/api/switch` 登录文件写入成功后遇到该歧义返回 200 + `syncWarning`，前端显示黄色警告而非红色「切换失败」，并明确提示账号备份与切换不受影响。
- 承袭 2.0.2：自动更新下载多源回退——`checkUpdate` 并发收集 GitHub 与 Gitee 两源候选，下载阶段逐个尝试；连接超时（15s）、响应空闲超时（30s）、断连或 SHA-256 校验失败时自动切换下一源，成功后记为粘性优先。修复 GitHub 资产 CDN `connect ETIMEDOUT` / `ECONNRESET` 导致更新卡死的问题。
- 承袭 2.0.1：修复账号切换成功后误报「切换失败: t is not defined」的问题。账号面板 render 作用域内调用了未定义的翻译函数 `t`（`t` 仅定义在 injectCodeBuddyIdeMode 内部），改用模块级 wbsTranslateString 安全调用。
- 注意：WorkBuddy 5.13+ 主进程不会因外部改写登录文件而重载登录态，切号后仍需重启客户端才生效，这是官方机制，非本工具 bug。

自动更新源：GitHub wanxiangsucai/WorkDaddy（主）、Gitee blansj_admin/work-daddy（备）；下载失败自动互备。

## SHA-256

### bl-v2.0.5

a25660a7accf04cf965374bfb869e42ce2b67b699a498ef9888c011b4949b8ac  CodeDaddy-CN-Setup-bl-v2.0.5.exe
cbc28e2b816b0eed3c032b5264d8515c6c21ca787d1c17a47da5aee6ba88bd0a  CodeDaddy-CN-Portable-bl-v2.0.5.zip
7864c563fd2bdec98035c386de00e327258ec86644fca881ae32f8b26903e767  CodeDaddy-Setup-bl-v2.0.5.exe
1e97c0dfc1ad0514aacd6fc9c7336a1f99112ddef26c97a626eceb0e6d5fab97  CodeDaddy-Portable-bl-v2.0.5.zip
ab269f9cd9a60346ced561d52021e7cdba275a2eaee289c1b583c857c0b7bb61  WorkDaddy-AI-Setup-bl-v2.0.5.exe
110c2595f77985e5d521a053361e67fb2df6106e38321601e658f372c43ea40e  WorkDaddy-AI-Portable-bl-v2.0.5.zip
fa35799bf6512317d766cbb4a0b592b981d69dff9525c83cc4d82657603b7a47  WorkDaddy-Setup-bl-v2.0.5.exe
46d99282924af3354ca7325b7ca36fee55e7a7fd42b6b599e7c0994ed4fb609b  WorkDaddy-Portable-bl-v2.0.5.zip

### bl-v2.0.4

7e8da58c5394ce69b37ff98fbb8012fa14488fd06ee1413fa2b4e74b0e9bf64c  CodeDaddy-CN-Setup-bl-v2.0.4.exe
6b5042badd95625b3fe9574b34b39a5d6d501eb908b60b7a6452bd1591c83c6f  CodeDaddy-CN-Portable-bl-v2.0.4.zip
e145579fef78bbc147c0fc41851a1280438e54d4ba0b7e89b911f15c7becea1a  CodeDaddy-Setup-bl-v2.0.4.exe
65cf1bfd4dbb10623cf4e2d3587f643e40ff8f0c603071f3871fd8d8f1317916  CodeDaddy-Portable-bl-v2.0.4.zip
f4d55e726f4ba0808d50c3818007778bb466251b43cc82c7c471d60f1470a00e  WorkDaddy-AI-Setup-bl-v2.0.4.exe
b011eaa727a33e8154924f7bc8bbf7ae455006fb527f54a00939ea26bf28d8ee  WorkDaddy-AI-Portable-bl-v2.0.4.zip
ff34490d9bfb604b2f76a33edbe3ff145ecba9c8421431f907c2a3839c040b3d  WorkDaddy-Setup-bl-v2.0.4.exe
88fee8e66d81bd0e072e8aadf0103e70f2f3cb299dbad04b6d748a59774a6511  WorkDaddy-Portable-bl-v2.0.4.zip

### bl-v2.0.4

b92279e0b9e210760739d40996b7d5388733091c0b8fd14ed0f65971ddd8f6c5  CodeDaddy-CN-Setup-bl-v2.0.3.exe
56eb39688da88867c51af6f4033d7221b521204721403f00ea4e2ed27f06741f  CodeDaddy-CN-Portable-bl-v2.0.3.zip
803b4b2cb0bc3ab02c345e2671dfde660a9ccbeb9df11d66c4be8df66f3b5584  CodeDaddy-Setup-bl-v2.0.3.exe
54c95cd1bafbd4810a804283d16e76fd6802922bc7bf06b00da0f12425f72d21  CodeDaddy-Portable-bl-v2.0.3.zip
f457b416559092ec14059ccc87a30535f6b49aa8e69134b34a5ecb754df63130  WorkDaddy-AI-Setup-bl-v2.0.3.exe
59569dcc91b082a31e8693e596818d806cf99cdca468deb7f4f55f3589ec72fe  WorkDaddy-AI-Portable-bl-v2.0.3.zip
7f40710627c26950534cf1b8b0f6a5b419a43d45a04bd479613dc0a84ff972b4  WorkDaddy-Setup-bl-v2.0.3.exe
26c923990c18a433336a72ba6b336fe103dbe1a370b5a7101b6acc36ac9d4a8c  WorkDaddy-Portable-bl-v2.0.3.zip
