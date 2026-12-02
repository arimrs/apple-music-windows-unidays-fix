# Changelog / 版本更新日志

## [v1.1.0] - 2026-12-03

### English
- **Fixed**: Bypassed Windows system HTTP proxy when connecting to local WebView2 CDP (`http://127.0.0.1:9229/json` and local WebSocket) in `scripts/bind_unidays_and_checkout.py`, preventing `502` / connection timeouts on machines with local system proxies configured.
- **Fixed**: Hardened the temporary `itmss://` protocol hook in `OneClickFix.ps1` by setting the required `URL Protocol` registry value, passing `%1` via a temporary `-File` helper (preventing special-character parsing issues), and restoring/cleaning up `HKCU:\Software\Classes\itmss` cleanly in `finally`.
- **Fixed**: Improved Python 3 detection in `OneClickFix.ps1` (skipping broken Microsoft Store aliases, avoiding premature stderr termination under `$ErrorActionPreference = "Stop"`, and showing clear bilingual install guidance).
- **Fixed**: Added proper CDP request-ID matching (`cdp_call`) and automatic WebSocket reconnect after navigating to clean `/music/subscribe` in `scripts/bind_unidays_and_checkout.py`.
- **Docs**: Included bilingual Apple Engineering bug report (`docs/APPLE_ENGINEER_BUG_REPORT.md`) and updated README documentation.

### 简体中文
- **修复**：`scripts/bind_unidays_and_checkout.py` 访问本机 `127.0.0.1:9229` WebView2 CDP 接口与 WebSocket 时显式绕过系统代理设置，彻底解决部分 Windows 环境因本地代理拦截回环地址导致的 `502` 或连接超时问题。
- **修复**：加固 `OneClickFix.ps1` 中的临时 `itmss://` 协议捕获逻辑——补全必需的 `URL Protocol` 注册表项、改用临时 `-File` 脚本安全接收 `%1` 参数（防止回调链接特殊字符解析异常），并在 `finally` 中完整清理还原注册表与临时文件。
- **修复**：优化 `OneClickFix.ps1` 的 Python 3 检测与依赖安装逻辑（自动跳过微软商店空壳别名，避免 `$ErrorActionPreference = "Stop"` 下因 stderr 误中断，并在缺失 Python 时给出双语提示）。
- **修复**：`scripts/bind_unidays_and_checkout.py` 完善 CDP `Runtime.enable` 响应 ID 匹配，并在跳转纯净 `/music/subscribe` 页面导致 WebSocket 断开时自动重连。
- **文档**：补充中英双语工程排错报告（`docs/APPLE_ENGINEER_BUG_REPORT.md`）并同步更新双语 README 说明。

## [v1.0.0] - 2026-11-14

### English
- **Added**: `FixAppleMusicStudent.bat` & `OneClickFix.ps1` one-click automated fix script with interactive and CLI bilingual support (`zh` / `en`).
- **Added**: Automatic `itmss://` redirect capture hook in `OneClickFix.ps1` so users do not need to manually extract `ud_s` from browser DevTools.
- **Added**: `scripts/bind_unidays_and_checkout.py` (`v1.0.0`) using the live Ember container (`Ember.Namespace.NAMESPACES`), `service:itunes-bag` (`updateUnidaysStatusSrv`), `Ember.$.ajax` (preserving native `X-Apple-Store-Front` & `X-Token` headers), and `route:music/subscribe` `startListening`.
- **Added**: Bilingual documentation (`README.md` in English, `README.zh-CN.md` in Simplified Chinese) and `docs/ERRORS_AND_FIXES.md`.
- **Security**: Strictly sanitized all code and documentation; zero hardcoded accounts, passwords, DSIDs, or tokens.

### 简体中文
- **新增**：`FixAppleMusicStudent.bat` 与 `OneClickFix.ps1` 一键修复工具，支持中英双语交互与命令行调用（`-Lang zh|en`）。
- **新增**：自动拦截捕获 `itmss://` 浏览器回跳链接中的 `ud_s` Token，无需手动打开浏览器开发者工具抓包，并在 `finally` 中自动还原清理注册表。
- **新增**：`scripts/bind_unidays_and_checkout.py` (`v1.0.0`)，基于真实 Ember 容器（`Ember.Namespace.NAMESPACES`）、`service:itunes-bag`（`updateUnidaysStatusSrv`）与 `Ember.$.ajax`（自动携带 `X-Apple-Store-Front` 与 `X-Token` 请求头）完成学生身份绑定，并在纯净 `/music/subscribe` 路由触发 `startListening` 原生结账。
- **新增**：中英双语文档（`README.zh-CN.md`、`README.md`）与 6 类错误排查手册（`docs/ERRORS_AND_FIXES.md`）。
- **安全脱敏**：全仓库与脚本 100% 去敏，不含任何个人账号、密码、DSID 或 Token。
