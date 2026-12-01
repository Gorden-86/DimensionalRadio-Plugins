# 插件接口参考

全部接口定义在 `DimensionalRadio.Plugin.Abstractions`（契约 v1）。本文按"你必须实现 → 按需实现 → 宿主给你什么 → 数据长什么样 → 预留扩展点"排序，每条接口列成员签名和触发时机。

## 一、基座：IRadioPlugin（必须实现）

所有插件实现它，宿主靠它认人、画设置页、管生命周期。

| 成员 | 类型 | 说明 |
|---|---|---|
| `Id` | `string` | 唯一标识，小写短横线，全仓库不可重复 |
| `Name` | `string` | 显示名称 |
| `Description` | `string` | 一句话说明，显示在插件中心卡片 |
| `Version` | `string` | 插件版本，跟程序集版本和清单 `version` 对齐 |
| `Settings` | `IReadOnlyList<PluginSetting>` | 设置项声明，空数组表示不需要配置 |
| `Initialize(IPluginContext context)` | `void` | 加载完成后宿主调一次，在这里拿上下文、初始化自己 |

生命周期：加载（MD5 + 契约声明过关）→ `Initialize` 调一次 → 宿主按能力接口按需调方法。卸载/更新时整个加载上下文被回收。

自动注入、不用手写的声明（SDK build targets 打到程序集上）：

| 声明 | 默认 | 怎么改 |
|---|---|---|
| `PluginContract`（契约版本） | 跟 SDK 包走 | 升级 SDK 包自动更新 |
| `AssemblyMetadata("PluginLicense")` | `MIT` | csproj 写 `<PluginLicense>Apache-2.0</PluginLicense>` |
| `AssemblyCompany`（作者） | 无 | csproj 写 `<Authors>你的名字</Authors>` |

## 二、能力接口（按需实现，可选接口不牵动契约版本）

### ILyricsPlugin —— 歌词源（广播-提交模型）

| 成员 | 签名 | 触发时机 |
|---|---|---|
| `OnTrackChangedAsync` | `Task<bool> (LyricRequest request, ILyricsSink sink, CancellationToken)` | 每次换歌，宿主给**每个**歌词源广播一次；返回 `true` = 已向 sink 交词 |

规矩：宿主不 await 不催，方法内随便跑异步；同一首歌里后交的词顶先交的，切歌后才交到的被丢弃；多个歌词源并存互不干扰，谁先交谁先上屏。

### ILyricsImporter —— 字幕文件导入

| 成员 | 签名 | 触发时机 |
|---|---|---|
| `Extensions` | `IReadOnlyList<string>` | 声明能吃的扩展名（小写带点，如 `.ass`） |
| `ParseAsync` | `Task<LyricDocument> (string filePath, CancellationToken)` | 用户在「导入字幕」选了匹配扩展名的文件；失败抛 `PluginException`，消息直接给用户 |

ASS 的 `\k` 逐字标签映射成 `LyricWord` 就能吃到逐字扫描；SRT 没有逐字，整句常亮。

### IVideoSourcePlugin —— 视频源

| 成员 | 签名 | 触发时机 |
|---|---|---|
| `SearchAsync` | `Task<IReadOnlyList<SourceVideo>> (string keyword, CancellationToken)` | 用户在场景页搜视频 |
| `DownloadAsync` | `Task<DownloadedVideo> (SourceVideo video, string targetDirectory, IProgress<double>?, CancellationToken)` | 用户点下载；存什么格式插件自己定，宿主拿路径建场景 |

**targetDirectory 是怎么给的**：值就是用户在设置里配置的视频目录（`Settings.VideoDirectory`），宿主调用前已确保目录存在。规矩三条：

1. 插件把文件写进这个目录，文件名和格式插件自己定（比如按清晰度命名 mp4）；
2. 返回的 `DownloadedVideo.Path` 必须是实际落盘文件的完整路径，宿主拿它建场景；
3. 这是插件**唯一**允许写的位置 —— 写别处属于沙盒违规。文件落地后归宿主管：登记进曲库、统一清理孤儿文件，插件不用管后续。

HTTP 下载本身也是插件自己的事（宿主不代下载），带自己的 HTTP 客户端、处理防盗链和清晰度协商，期间用 `IProgress<double>`（0~1）汇报进度给 UI。

### IVideoPanelPlugin —— 视频面板（继承 IVideoSourcePlugin，可选升级）

| 成员 | 签名 | 触发时机 |
|---|---|---|
| `GetPartsAsync` | `Task<IReadOnlyList<SourcePart>> (SourceVideo, CancellationToken)` | 选片面板列分 P |
| `GetPreviewUrlAsync` | `Task<string?> (SourceVideo, SourcePart, CancellationToken)` | 下载前预览；返回能直接丢给播放器的带声音地址，不落盘 |
| `DownloadPartAsync` | `Task<DownloadedVideo> (SourceVideo, SourcePart, string targetDirectory, IProgress<double>?, CancellationToken)` | 按集下载 |

实现了它宿主自动升级成面板模式；检测不到就退化成整条下载。

### ILoginPlugin —— 扫码登录

| 成员 | 签名 | 触发时机 |
|---|---|---|
| `BeginLoginAsync` | `Task<QrLoginSession> (CancellationToken)` | 用户点「扫码登录」；拿到二维码 PNG 和轮询 key |
| `PollLoginAsync` | `Task<QrLoginResult> (QrLoginSession, CancellationToken)` | 宿主定时轮询，用户确认前一直返回 Waiting/Scanned |

### IDesktopPanelPlugin —— 桌面美化面板

| 成员 | 签名 | 触发时机 |
|---|---|---|
| `RefreshPanel` | `void ()` | 启动、插件重载、设置页保存之后宿主都调一次；宿主保证 UI 线程 |

插件自己读设置决定摆上桌面、收走还是按新参数重摆（桌面频谱就这么做的）。

### IOpenSourcePlugin —— 开源声明

| 成员 | 签名 | 触发时机 |
|---|---|---|
| `OpenSourceNotices` | `IReadOnlyList<OssNotice>` | 静态声明；宿主汇总进「开源许可」窗口的插件分组 |

引入第三方开源库必须声明（库名/版本/协议/主页/用途）；SDK 包和系统运行时不用声明。

## 三、宿主给你的能力：IPluginContext

`Initialize` 时拿到，插件和宿主的全部通道，别的东西都摸不到。

| 方法 | 签名 | 说明 |
|---|---|---|
| `GetSetting` | `string (string key)` | 读本插件某设置项当前值；没配过返回默认值 |
| `SetSetting` | `void (string key, string value)` | 写本插件设置项：宿主负责进内存、落盘、同步设置页控件，写完喊插件重走一遍（桌面面板重摆）。给面板上直接改设置的入口用（锁钮、右键菜单） |
| `GetCoverImage` | `byte[]? ()` | 当前播放封面原始字节（PNG/JPEG），没在播返回 null |
| `GetThemeAccent` | `string ()` | 主程序当前配色的强调色，带 # 的 hex（如 `#7DD3FC`） |
| `Log` | `void (string message)` | 写主程序日志，带插件 Id 前缀 |

## 四、数据记录

| 记录 | 字段 | 用在哪 |
|---|---|---|
| `PluginSetting` | Key, Label, Description, Type, DefaultValue, Choices?, Group?, GroupHint?, ShowWhen? | 设置项声明（见下节） |
| `SourceVideo` | Id, Title, Author, CoverUrl?, Duration | 视频搜索结果 |
| `SourcePart` | Id, Page, Title, Duration | 一集；单集视频也有一条，Id 是这集的身份 |
| `DownloadedVideo` | Path, Quality | 下载结果，宿主拿 Path 建场景 |
| `QrLoginSession` | Key, Url, QrPng | 一次登录会话，QrPng 是二维码 PNG 字节 |
| `QrLoginResult` | State, Credential?, Message | 轮询结果；成功时 Credential 可直接存 |
| `QrLoginState` | Waiting / Scanned / Expired / Success / Failed | 扫码状态 |
| `LyricRequest` | Title, Artist, Album, DurationSeconds? | 换歌广播的请求，时长用来分辨同名不同版本 |
| `LyricDocument` | Lines, Source | 一首歌的歌词，行已按时间排好，Source 是给人看的来源名 |
| `LyricLine` | Start, End, Text, Translation?, Romanization?, Words | 一行歌词（秒）；译文/音译没有就是 null |
| `LyricWord` | Start, End, Text | 逐字的一片；Words 为空说明整行只对到行级 |
| `OssNotice` | Name, Version, License, Url, Usage | 一条开源致谢 |

## 五、设置项模型（PluginSetting）

值统一按字符串存，宿主按 `Type` 渲染控件：`Text` 文本框、`Flag` 开关、`Choice` 下拉（配 `Choices`）、`Color` 调色板（宿主画色块按钮 + 取色窗）。

| 参数 | 说明 |
|---|---|
| `Key` | 读写设置用的键 |
| `Label` | 设置页显示的名称 |
| `Description` | 说明文字 |
| `DefaultValue` | 没配过时 `GetSetting` 返回的值 |
| `Choices` | Choice 类型的选项列表 |
| `Group` | 填了就把相邻同名组收进一个可折叠抽屉 |
| `GroupHint` | 抽屉底部那行说明 |
| `ShowWhen` | 条件显示：`"key=值"` —— 同插件那个设置项的当前值相等时才出现（"选了自定义才亮出调色板"） |

**注意坑**：record 主构造 9 个参数，带 `Choices` 又要分组时 `Group` 必须紧跟数组（第 7 位），多塞一个 null 会把 `Group` 顶成 null，抽屉被切断。

## 六、预留扩展点

**加新能力的规矩**：新增一个能力接口 = 加**可选**接口，不牵动契约版本，老插件照样装；改已有接口签名/删成员 = 契约版本加一（`src/Directory.Build.props` 单一来源），全部插件重编。

当前预留的能力位（接口已在契约里、宿主已接线，随时可以新写插件占上）：

- **视频源**：`IVideoSourcePlugin` / `IVideoPanelPlugin` —— 任意网站视频搜索下载
- **歌词源**：`ILyricsPlugin` —— 任意歌词站，广播来了自己决定找不找
- **字幕导入**：`ILyricsImporter` —— 声明扩展名就自动路由文件
- **扫码登录**：`ILoginPlugin` —— 需要登录态的插件（B站在用）
- **桌面面板**：`IDesktopPanelPlugin` —— 频谱、氛围灯等常驻装饰窗
- **登录态复用**：`IPluginContext` 暂无跨插件凭据共享；需要登录的插件各自实现 `ILoginPlugin`

**硬边界**（不是预留，是禁止）：摸宿主内部对象、自由写文件系统、注入界面控件、常驻后台、抢 Id。详见 sdk/README.md「插件不允许干什么」。
