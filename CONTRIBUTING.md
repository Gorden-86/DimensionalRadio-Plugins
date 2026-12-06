# 投稿与贡献指南 · Contributing

欢迎向 **次元电台插件与样式包仓库（DimensionalRadio-Plugins）** 投稿你开发的插件、桌面挂件、歌词/视频源或主题样式包！

---

## 1. 开发准备

- **开发插件**：阅读 [sdk/README.md](sdk/README.md) 与 [sdk/API.md](sdk/API.md)，引用本仓库 `sdk/` 下的 `DimensionalRadio.Plugin.Abstractions` NuGet 包进行开发。
- **制作样式包**：阅读 [themes/README.md](themes/README.md)，按规范编写 `theme.json`（支持 15 键色盘、背景图、预览图与自定义导航图标）。
- **本地调试**：在次元电台「设置 → 关于」底部连续点击版权文字 5 次进入开发者选项，可临时跳过 MD5 校验调试你本地编译的 DLL。

---

## 2. 投稿流程

### 方式一：提交 Pull Request（推荐）
1. Fork 本仓库并创建新分支。
2. 将打包好的 `.zip` 放入 `packages/` 目录：
   - 插件 zip 内仅放主插件 DLL 及其必需的第三方依赖 DLL，**不要包含 `DimensionalRadio.Plugin.Abstractions.dll`**。
   - 样式包 zip 内包含 `theme.json` 及引用的图片资源。
3. 在 [plugins.json](plugins.json) 中新增或更新对应条目，确保以下字段准确无误：
   - `id`（全仓库唯一，仅小写字母、数字和 `-`）、`name`、`description`、`author`、`version`、`kind`、`license`、`homepage`
   - `downloadUrl`、`md5`（zip MD5）、`size`（zip 字节数）
   - 插件类需完整填写 `file`、`fileMd5` 以及 `deps`（所有随包依赖 DLL 的文件名与 MD5）
   - 若插件需要联网，请补充 `termsOfUse` 与 `privacyPolicy` 说明
4. 提交 PR 并附上源码仓库链接与本地运行截图。

### 方式二：通过 Issue 投稿
如果不熟悉 Git 操作，也可以前往 [Issues](https://github.com/Gorden-86/DimensionalRadio-Plugins/issues) 选择「插件 / 样式包投稿」模板提交你的开源仓库链接与说明。

---

## 3. 审核标准

- **开源可审计**：插件必须提供可公开访问的源码仓库（纯闭源或混淆二进制不予收录）。
- **安全与隐私**：不得收集与功能无关的个人隐私、不得暗中联网或执行未声明的高危操作。
- **版权合规**：不得包含未授权的商业字体、付费素材或侵权内容。
- **命名与体验**：遵循次元电台契约规范，支持热卸载与异常隔离，不影响主程序稳定运行。
