# AGENTS.md

面向 AI Coding Agent 与维护者的 `DimensionalRadio-Plugins` 仓库工程指南。

---

## 1. 仓库定位

本仓库是 **次元电台（Dimensional Radio）** 的官方插件、运行时与样式包分发仓库，供主程序「插件中心」在线拉取清单、校验完整性与一键安装。

主程序仓库：`https://github.com/Gorden-86/DimensionalRadio`

---

## 2. 目录结构

```text
DimensionalRadio-Plugins/
├── plugins.json         # 插件中心主清单（version: 3），含所有可安装条目的元数据与 MD5
├── packages/            # 所有插件、运行时与样式包的 .zip 压缩包
├── sdk/
│   ├── README.md        # 插件开发快速入门
│   ├── API.md           # SDK 完整契约接口参考
│   └── DimensionalRadio.Plugin.Abstractions.*.nupkg
└── themes/
    ├── README.md        # 样式包（含图标/背景图/预览图）制作指南
    └── <theme-id>/      # 官方主题源码目录
```

---

## 3. 修改 `plugins.json` 与发包红线

1. **三处哈希必须 100% 实测一致**（一律小写 32 位十六进制 MD5）：
   - `md5`：`packages/*.zip` 文件本身的 MD5；
   - `fileMd5`：压缩包内主插件 DLL（`file` 字段）的 MD5；
   - `deps[].md5`：压缩包内每一个第三方依赖 DLL 的 MD5，遗漏任何 DLL 都会被主程序 `PluginLoader` 拒绝载入。
2. **严禁把 `DimensionalRadio.Plugin.Abstractions.dll` 打进插件 zip**：
   - 契约程序集由主程序统一提供，插件工程引用时必须设为 `Private="false"` / `ExcludeAssets="runtime"`。
3. **版本同步**：
   - `plugins.json` 的 `version` 必须与插件 DLL 的程序集版本一致，否则插件中心会持续误报「有更新」。
4. **推荐排序**：
   - `libmpv`（`id: "mpv"`）保持位于首位且 `recommended: true`，确保新用户进入插件中心第一时间可安装视频壁纸渲染引擎。
5. **编码**：
   - `plugins.json` 必须使用 **UTF-8（无 BOM）** 编码保存，修改后务必回读 JSON 校验格式无误。
