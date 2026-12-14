# Security Policy · 安全政策

## 仓库安全机制

本仓库分发的每一个插件、运行时与样式包均通过 [plugins.json](plugins.json) 登记完整的文件名与 MD5 校验值。次元电台主程序在默认模式下仅加载与官方清单完全一致的文件，拦截任何被篡改或未登记的 DLL。

---

## Reporting a Security Issue · 报告安全或违规问题

如果你发现本仓库收录的某个插件、运行时或样式包存在以下问题，**请勿在公开 Issue 披露利用细节**：
- 存在安全漏洞（如路径穿越、命令注入、任意代码执行、凭据泄露）
- 存在恶意行为、未声明的数据上传或与公开源码不符的二进制产物
- `plugins.json` 与 `packages/*.zip` 哈希异常

请通过以下通道私密报告：
- 前往本仓库 **Security → Advisories → Report a vulnerability**：
  `https://github.com/Gorden-86/DimensionalRadio-Plugins/security/advisories/new`

### 处理承诺
- 通常在 **72 小时内** 确认受理；
- 一经核实存在恶意行为或高危漏洞，维护者会立即从 `plugins.json` 下架问题插件并发布修复通告。

### **不在漏洞范围内的情形**：
  - 用户主动开启「开发者模式（跳过插件来源校验）」后加载了未验证或恶意 DLL；
  - 从非官方渠道下载并运行了被篡改的第三方插件、样式包或安装包。
  - 仅存在于**历史版本**中、在仓库**当前最新版插件中无法复现的问题**。
