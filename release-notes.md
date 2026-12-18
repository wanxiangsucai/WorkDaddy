# 冰蓝V2.0.1 (bl-v2.0.1)

Windows 四产品安装包与便携包。品牌为 WorkDaddy 系列；「冰蓝」为本版本中文版本号，英文版本串 bl-v2.0.1。

本版修复：
- 修复账号切换成功后误报「切换失败: t is not defined」的问题。账号面板 render 作用域内调用了未定义的翻译函数 `t`（`t` 仅定义在 injectCodeBuddyIdeMode 内部），当定时任务同步发生时会抛 ReferenceError 并被 .catch 误报为切换失败；改用模块级 wbsTranslateString 安全调用。
- 该误报在 WorkBuddy 5.13+ 上更容易触发（切号路径更常走到定时任务同步分支）。注意：WorkBuddy 5.13+ 主进程不会因外部改写登录文件而重载登录态，切号后仍需重启客户端才生效，这是官方机制，非本工具 bug。

自动更新源：GitHub wanxiangsucai/WorkDaddy（主）、Gitee blansj_admin/work-daddy（备）。

## SHA-256

367add7c5ee0e04f793fb0e74fa59a23eb14c9e61865d67d51efad6fae9b5446  CodeDaddy-Setup-bl-v2.0.1.exe
3e623eaa5e7f5a88031502ad25c05317adff6e1417156eddfa786ee7a259bc57  CodeDaddy-CN-Setup-bl-v2.0.1.exe
5291c3535a1c39c1c1062b5e8170696b4066328d9efadf422cc50359860076cd  WorkDaddy-AI-Setup-bl-v2.0.1.exe
a273039f45b9b78c135837b6b98ebae02de96288fc1ec105a33ca51667a2fa0f  WorkDaddy-AI-Portable-bl-v2.0.1.zip
a6ce7faeca0d1aec178fd4247674e42495c4db325240ba7e52137b7fb6a075dc  CodeDaddy-CN-Portable-bl-v2.0.1.zip
cbb994882575acaf33ae0bb0e0613c7b4338c64d601c50c9b9fc8574b29a216c  WorkDaddy-Portable-bl-v2.0.1.zip
d5656fe08572740f2465546cbe9a0737056112a14fc3c90a5ca1d56fe30f88dd  CodeDaddy-Portable-bl-v2.0.1.zip
f701ea77aca8e2c31c8880ce3e356104c50b62fdef91e23eea258d482edd465d  WorkDaddy-Setup-bl-v2.0.1.exe
