# 冰蓝V2.0.3 (bl-v2.0.3)

Windows 四产品安装包与便携包。品牌为 WorkDaddy 系列；「冰蓝」为本版本中文版本号，英文版本串 bl-v2.0.3。

本版修复：
- 修复账号切换成功后误报「切换失败: 个人版与企业版共用官方会话 UID，无法可靠区分会话归属」的问题。该歧义是安全保护（同一官方 UID 同时存在个人版与企业版身份时无法可靠判定会话归属），账号切换本身已成功、会话/定时任务同步被跳过。现在 `/api/switch` 登录文件写入成功后遇到该歧义返回 200 + `syncWarning`，前端显示黄色警告而非红色「切换失败」，并明确提示账号备份与切换不受影响。
- 承袭 2.0.2：自动更新下载多源回退——`checkUpdate` 并发收集 GitHub 与 Gitee 两源候选，下载阶段逐个尝试；连接超时（15s）、响应空闲超时（30s）、断连或 SHA-256 校验失败时自动切换下一源，成功后记为粘性优先。修复 GitHub 资产 CDN `connect ETIMEDOUT` / `ECONNRESET` 导致更新卡死的问题。
- 承袭 2.0.1：修复账号切换成功后误报「切换失败: t is not defined」的问题。账号面板 render 作用域内调用了未定义的翻译函数 `t`（`t` 仅定义在 injectCodeBuddyIdeMode 内部），改用模块级 wbsTranslateString 安全调用。
- 注意：WorkBuddy 5.13+ 主进程不会因外部改写登录文件而重载登录态，切号后仍需重启客户端才生效，这是官方机制，非本工具 bug。

自动更新源：GitHub wanxiangsucai/WorkDaddy（主）、Gitee blansj_admin/work-daddy（备）；下载失败自动互备。

## SHA-256

b92279e0b9e210760739d40996b7d5388733091c0b8fd14ed0f65971ddd8f6c5  CodeDaddy-CN-Setup-bl-v2.0.3.exe
56eb39688da88867c51af6f4033d7221b521204721403f00ea4e2ed27f06741f  CodeDaddy-CN-Portable-bl-v2.0.3.zip
803b4b2cb0bc3ab02c345e2671dfde660a9ccbeb9df11d66c4be8df66f3b5584  CodeDaddy-Setup-bl-v2.0.3.exe
54c95cd1bafbd4810a804283d16e76fd6802922bc7bf06b00da0f12425f72d21  CodeDaddy-Portable-bl-v2.0.3.zip
f457b416559092ec14059ccc87a30535f6b49aa8e69134b34a5ecb754df63130  WorkDaddy-AI-Setup-bl-v2.0.3.exe
59569dcc91b082a31e8693e596818d806cf99cdca468deb7f4f55f3589ec72fe  WorkDaddy-AI-Portable-bl-v2.0.3.zip
7f40710627c26950534cf1b8b0f6a5b419a43d45a04bd479613dc0a84ff972b4  WorkDaddy-Setup-bl-v2.0.3.exe
26c923990c18a433336a72ba6b336fe103dbe1a370b5a7101b6acc36ac9d4a8c  WorkDaddy-Portable-bl-v2.0.3.zip
