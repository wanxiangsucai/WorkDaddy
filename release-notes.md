# 冰蓝V2.0.2 (bl-v2.0.2)

Windows 四产品安装包与便携包。品牌为 WorkDaddy 系列；「冰蓝」为本版本中文版本号，英文版本串 bl-v2.0.2。

本版修复：
- 自动更新下载加入多源回退：`checkUpdate` 并发收集 GitHub 与 Gitee 两个源上同版本的安装包候选，下载阶段逐个尝试；某一源连接超时（15s）、响应空闲超时（30s）、断连或 SHA-256 校验失败时，自动切换到下一个源重试，成功后把该源记为粘性优先。修复 GitHub 资产 CDN `connect ETIMEDOUT` / `ECONNRESET` 导致自动更新卡死的问题（Gitee 镜像可正常下载）。
- 承袭 2.0.1：修复账号切换成功后误报「切换失败: t is not defined」的问题。账号面板 render 作用域内调用了未定义的翻译函数 `t`（`t` 仅定义在 injectCodeBuddyIdeMode 内部），改用模块级 wbsTranslateString 安全调用。
- 注意：WorkBuddy 5.13+ 主进程不会因外部改写登录文件而重载登录态，切号后仍需重启客户端才生效，这是官方机制，非本工具 bug。

自动更新源：GitHub wanxiangsucai/WorkDaddy（主）、Gitee blansj_admin/work-daddy（备）；下载失败自动互备。

## SHA-256

3cab5f655a60178310ec35aeace8eaad7dc38f870c83e6fe8a0c75a49913b0e1  CodeDaddy-CN-Setup-bl-v2.0.2.exe
ffc6575b7e7a1568757e6212ea7ec617af4f5ff54e44bde30204559faf73b59f  CodeDaddy-CN-Portable-bl-v2.0.2.zip
46dc9117fbd09bbbd96f7ccb4bf590edb233819c09fa3adf750715030763003a  CodeDaddy-Setup-bl-v2.0.2.exe
527c6fbee8e600fea7afaf04f4f9e6c9386f4c48cb8ad97211507d96996c9d74  CodeDaddy-Portable-bl-v2.0.2.zip
44d0d2d0af9d61808c2bce6a2779a3a2536235e4eca61214e178f20e87022b61  WorkDaddy-AI-Setup-bl-v2.0.2.exe
61d99dd205c1c0d316dc1200ed8ae4b1b8af6f305857e46e7a0f45564f79c22b  WorkDaddy-AI-Portable-bl-v2.0.2.zip
7a035e6a132f83a70252153d54c0245dd46526c5558c4a95ef89fc21d20594e4  WorkDaddy-Setup-bl-v2.0.2.exe
47ea19987b605c320ba9de4f3bc82f05e0a3228698f97a95f64dafe1d8a9dd5e  WorkDaddy-Portable-bl-v2.0.2.zip
