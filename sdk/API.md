# 插件接口参考

全部接口定义在 `DimensionalRadio.Plugin.Abstractions`（SDK v1.6.0 / 契约 v1）。本文按"你必须实现 → 按需实现 → 宿主给你什么 → 数据长什么样 → 预留扩展点"排序，每条接口列成员签名和触发时机。

## 一、基座：IRadioPlugin（必须实现）

所有插件实现它，宿主靠它认人、画设置页、管生命周期。

| 成员 | 类型 | 说明 |
|---|---|---|
| `Id` | `string` | 唯一标识，小写短横线，全仓库不可重复 |
| `Name` | `string` | 显示名称 |
| `Description` | `string` | 一句话说明，显示在插件中心卡片 |
| `Version` | `string` | 插件版本，跟程序集版本和清单 `version` 对齐 |
| `Author` | `string` | （可选，默认空）作者名；留空时宿主回退读程序集 `Authors/Company` |
| `Copyright` | `string` | （可选，默认空）版权声明（如 `© 2026 Author`）；留空时回退读程序集 `Copyright` |
| `Homepage` | `string` | （可选，默认空）项目主页 URL；留空时回退读 `AssemblyMetadata("PluginHomepage")` |
| `Settings` | `IReadOnlyList<PluginSetting>` | 设置项声明，空数组表示不需要配置 |
| `Initialize(IPluginContext context)` | `void` | 加载完成后宿主调一次，在这里拿上下文、初始化自己 |
| `Shutdown()` | `void` | 卸载、重载流程中宿主调用，收尾用。带默认空实现，没有要清理的资源可以不实现 |

### 生命周期契约

完整路径：加载（MD5 + 契约声明过关）→ `Initialize` 调一次 → 宿主按能力接口按需调方法 → 卸载/更新的收尾流程中 `Shutdown` 被调用 → 整个加载上下文被回收。

插件必须遵守的边界：

1. **不要假设自己和主程序同寿**。插件可能在任何一次卸载、更新、禁用中结束生命周期，宿主随时可能不再调用你的任何方法。
2. **生命周期结束后不得继续向宿主提交结果**。歌词提交、下载结果、日志都会被宿主拒绝或丢弃；别把"提交成功"写进自己的状态假设。
3. **`Shutdown` 里收干净**：关掉自己开的窗口、停掉计时器和后台任务、解掉事件订阅、放开持有的宿主对象引用。宿主在正常卸载、重载流程中调用它；插件不得依赖它只被调用一次，必须保证重复调用不会出错（频谱插件的实现就是关窗口 + 置空引用，天然幂等，可参考示例）。主程序退出时不保证调用 `Shutdown`。
4. **桌面面板插件的禁用路径是 `RefreshPanel`**：用户在设置页关掉插件开关后宿主会再调一次 `RefreshPanel`，插件读到关闭状态就该把桌面窗口收走——这是禁用场景的收尾时机，`Shutdown` 覆盖的是卸载场景。
5. **别拿 `Shutdown` 当存盘时机**：需要持久化的状态在 `SetSetting` 写回时就已经落盘了，收尾阶段不存在"最后一次保存"的保证。
6. **资源释放尽早在 `Shutdown` 做，不靠终结器**。加载上下文回收依赖没有存活引用，窗口没关、任务没停都会导致插件 DLL 被占用、卸载延迟到下次启动。

自动注入、不用手写的声明（SDK build targets 打到程序集上）：

| 声明 | 默认 | 怎么改 |
|---|---|---|
| `PluginContractAttribute`（契约版本声明） | 跟 SDK 包走 | 升级 SDK 包自动更新；程序集特性，SDK build targets 自动注入，不要自己 `new` |
| `AssemblyMetadata("PluginLicense")` | `MIT` | csproj 写 `<PluginLicense>Apache-2.0</PluginLicense>` |
| `AssemblyMetadata("PluginFooter")` | 无 | 可选：在代码顶部写 `[assembly: AssemblyMetadata("PluginFooter", "...")]`，宿主会在该插件设置卡片最底部单独起行渲染（支持 `\n` 换行），适合标明数据来源或免责声明 |
| `AssemblyCompany`（作者） | 无 | csproj 写 `<Authors>你的名字</Authors>` |

## 二、能力接口（按需实现，可选接口不牵动契约版本）

### ILyricsPlugin —— 歌词源（广播-提交模型）

| 成员 | 签名 | 触发时机 |
|---|---|---|
| `OnTrackChangedAsync` | `Task<bool> (LyricRequest request, ILyricsSink sink, CancellationToken)` | 每次换歌，宿主给**每个**歌词源广播一次；返回 `true` = 已向 sink 交词 |

`ILyricsSink` 是这次广播专用的提交通道，只有一个方法：

| 成员 | 签名 | 说明 |
|---|---|---|
| `Submit` | `void (LyricDocument document)` | 交一份本次请求的歌词；宿主按请求序号接收，切歌后交的会被丢弃 |

规矩：宿主不 await 不催，方法内随便跑异步；切歌后才交到的词被丢弃；多个歌词源并存互不干扰，**都收下按来源存**。上屏规则由宿主与用户决定：默认「自动」= 先交到先用；用户可以在桌面歌词右键菜单里锁定某个来源，锁定后只认那家交的词（换歌保持锁定，切回「自动」解除）。插件不做来源比较，`LyricDocument.Source` 填清楚来源名就行，用户菜单里认的就是它。

`LyricRequest` 除了歌名、歌手、专辑、时长，还带几个可选字段：`PlaybackSourceId`（SMTC 的播放器身份，按播放器分流清洗用）、`CanonicalTitle` / `CanonicalArtist` / `CanonicalAlbum`（宿主从播放器内存读到的站内标准名，拿它搜更准）、`AppleSongId`（Apple Music 播放时锁定的曲库 ID，可直查 Apple 歌词）。用不上的插件可以完全不管它们。

### 请求时效性（必须遵守）

**sink 就是这次请求的句柄**。宿主每次换歌广播都发新的 `ILyricsSink`，内部带请求序号；你只能往**本次调用传给你的 sink** 提交，宿主收到提交后核对序号，不属于当前这首歌的提交直接丢弃。由此推出：

1. **提交不保证被接受**。切歌、重复请求、插件被禁用之后才交到的结果都会被宿主丢弃——你的返回值 `true` 只表示"我交了"，不代表上屏了。不要基于"提交必成功"维护内部状态。
2. **`A → B → A` 的切歌序列是安全的**：切回 A 时宿主发的是新一轮广播，A 的旧请求结果对应旧 sink，交了也会被序号拦下；你该做的是正常响应新一轮广播，而不是缓存旧结果试图复用。
3. **响应取消令牌**。宿主切歌时会取消上一轮广播的 `CancellationToken`，`OnTrackChangedAsync` 里读流、发请求时把令牌传下去（`HttpClient` 等原生支持）。切歌后继续跑完旧搜索不算错，但白耗流量；宿主靠序号兜底，你靠取消省资源。
4. **禁用/卸载后不得再提交**。已经结束生命周期的插件，其结果宿主一律丢弃；接了取消令牌就别再爬旧请求。
5. 这套机制不改变宿主的仲裁规则：多源提交都收下按来源存，默认自动先到先用，用户可锁定来源（见能力接口一节），由宿主说了算，插件不做来源比较。

### ILyricsImporter —— 字幕文件导入

| 成员 | 签名 | 触发时机 |
|---|---|---|
| `Extensions` | `IReadOnlyList<string>` | 声明能吃的扩展名（小写带点，如 `.ass`） |
| `ParseAsync` | `Task<LyricDocument> (string filePath, CancellationToken)` | 用户在「导入字幕」选了匹配扩展名的文件；失败抛 `PluginException`，消息直接给用户 |

ASS 的 `\k` 逐字标签映射成 `LyricWord` 就能吃到逐字扫描；SRT 没有逐字，整句常亮。

### ILyricsTimingPlugin —— 歌词时间轴偏移（可选）

| 成员 | 签名 | 说明 |
|---|---|---|
| `OffsetSeconds` | `double { get; }` | 当前偏移秒数；正数把歌词延后，负数提前。宿主每个渲染帧都读，保持轻量 |

宿主在歌词源交词后、入库前按这个值整份平移时间轴；桌面歌词、来源切换、之后接歌词的插件拿到的都是偏移后的轴。插件不要自己改 `LyricDocument` 的 `Start` / `End`，也不要为了改偏移重建文档。

典型做法是桌面控制条：偏移存字段，`OffsetSeconds` 直接返回；用户点 −/+ 时改字段并写回设置：

```csharp
public sealed class MyOffsetPlugin : IRadioPlugin, ILyricsTimingPlugin
{
    private double _offset;

    public double OffsetSeconds => _offset;

    private void Nudge(double delta)
    {
        // _context 在 Initialize 里拿到
        _offset = Math.Clamp(_offset + delta, -10, 10);
        _context.SetSetting("offset", _offset.ToString(CultureInfo.InvariantCulture));
    }
}
```

正数延后、负数提前。宿主每帧读 `OffsetSeconds`，getter 里别发请求、别遍历歌词。可选接口，普通插件不用实现。

### IVideoSourcePlugin —— 视频源

| 成员 | 签名 | 触发时机 |
|---|---|---|
| `SearchAsync` | `Task<IReadOnlyList<SourceVideo>> (string keyword, CancellationToken)` | 用户在场景页搜视频 |
| `DownloadAsync` | `Task<DownloadedVideo> (SourceVideo video, string targetDirectory, IProgress<double>?, CancellationToken)` | 用户点下载；存什么格式插件自己定，宿主拿路径建场景 |

**targetDirectory 是怎么给的**：值就是用户在设置里配置的视频目录（`Settings.VideoDirectory`），宿主调用前已确保目录存在。规矩三条：

1. 插件把文件写进这个目录，文件名和格式插件自己定（比如按清晰度命名 mp4）；
2. 返回的 `DownloadedVideo.Path` 必须是实际落盘文件的完整路径，宿主拿它建场景；
3. 这是插件**唯一**允许写的位置，写别处违反 API 规范。要说透：这是契约约束，不是操作系统沙箱——插件代码实际拥有更广的文件访问能力，越界写入宿主目前的防线只有信任登记和你的自觉。文件落地后归宿主管：登记进曲库、统一清理孤儿文件，插件不用管后续。

**交付契约**（宿主会按这些约定验收你的返回值）：

- **返回即承诺成功**。`DownloadAsync` 正常返回时，`Path` 必须指向真实存在、可读、完整下载完的文件；分段下载（多 part 拼接）必须全部落地并合并完成才能返回。把半成品当成功结果返回，宿主建场景会失败，责任在插件。
- **失败抛异常，取消抛 `OperationCanceledException`**。宿主区分三种结局：正常返回 = 成功；`OperationCanceledException`（或其子类）= 用户取消；其他异常 = 失败。异常消息会展示给用户，写人话。
- **取消和失败要清理现场**。下载中途取消或出错，插件要删掉自己写的半成品文件和临时文件（`.part`、`.tmp` 之类），不要把垃圾留在用户目录里；别的插件或宿主落的文件不要动。
- **不得覆盖已有文件**。目标目录里已经有同名文件时，换个文件名（加序号/清晰度后缀），或者复用它并确认内容完整后再返回——总之不能默默覆盖用户的文件。
- **进度规范**：`IProgress<double>` 取值 0~1（0.5 = 一半），宿主映射成百分比；粒度随意，建议按数据块更新，别每字节一报。
- 宿主拿到 `Path` 后会验证文件存在才建场景；路径指向目录、不存在或不可读的结果直接按失败处理。

HTTP 下载本身也是插件自己的事（宿主不代下载），带自己的 HTTP 客户端、处理防盗链和清晰度协商，期间用 `IProgress<double>`（0~1）汇报进度给 UI。

### IVideoPanelPlugin —— 视频面板（继承 IVideoSourcePlugin，可选升级）

| 成员 | 签名 | 触发时机 |
|---|---|---|
| `GetPartsAsync` | `Task<IReadOnlyList<SourcePart>> (SourceVideo, CancellationToken)` | 选片面板列分 P |
| `GetPreviewUrlAsync` | `Task<string?> (SourceVideo, SourcePart, CancellationToken)` | 下载前预览；返回能直接丢给播放器的带声音地址，不落盘 |
| `DownloadPartAsync` | `Task<DownloadedVideo> (SourceVideo, SourcePart, string targetDirectory, IProgress<double>?, CancellationToken)` | 按集下载 |
| `CanRedownload` | `bool (string localPath)` | （可选，默认 `false`）判断是否认领某本地视频文件，支持在设置页「空间 → 视频管理」里按清晰度重下 |
| `RedownloadQualityAsync` | `Task<DownloadedVideo?> (string localPath, string quality, IProgress<double>?, CancellationToken)` | （可选，默认返回 `null`）按指定清晰度（如 `1080P`、`720P`、`480P`）重新下载并替换原文件 |

实现了它宿主自动升级成面板模式；检测不到就退化成整条下载。

### ILoginPlugin —— 扫码登录

| 成员 | 签名 | 触发时机 |
|---|---|---|
| `BeginLoginAsync` | `Task<QrLoginSession> (CancellationToken)` | 用户点「扫码登录」；拿到二维码 PNG 和轮询 key |
| `PollLoginAsync` | `Task<QrLoginResult> (QrLoginSession, CancellationToken)` | 宿主定时轮询，用户确认前一直返回 Waiting/Scanned |

成功拿到的 `Credential` 存进你自己的设置就是普通字符串，宿主不过手、不加密——见「敏感设置」一节的自守规矩。凭据过期不是异常状态：下次调用发现失效就引导用户重新走 `BeginLoginAsync`，别在日志里打印凭据内容。

### IDesktopPanelPlugin —— 桌面美化面板

| 成员 | 签名 | 触发时机 |
|---|---|---|
| `RefreshPanel` | `void ()` | 启动、插件重载、设置页保存、换歌以及主程序切换配色/样式包之后宿主都调一次；宿主保证 UI 线程 |

插件自己读设置决定摆上桌面、收走还是按新参数重摆（桌面频谱就这么做的）。**禁用插件的收尾就发生在这里**：开关关掉后再调的 `RefreshPanel` 就是你收走窗口的信号，别等 `Shutdown`。

带透明区的桌面挂件，推荐同时实现 `ILockablePanelPlugin` 和「点击穿透」：锁钮交给宿主注册表，穿透只在锁定且没有背景板时生效，空白落到桌面，锁钮保留可点。参考实现见下面「点击穿透推荐实现」。

### ILockablePanelPlugin —— 位置锁定纳入宿主统一管理（继承 IDesktopPanelPlugin，可选升级）

| 成员 | 签名 | 说明 |
|---|---|---|
| `ManagedWindows` | `IReadOnlyList<IManagedPanelWindow>` | 当前摆上桌面的可管理窗口；面板收起时返回空数组，不能返回 null |

实现它之后，面板窗口进宿主的**窗口注册表**：锁定状态、位置尺寸随时可查（宿主实时读自窗口实例，不存副本）；面板上点锁（写 `locked` 设置键）宿主自动收到通报；主程序的「锁定全部挂件 / 解锁全部挂件」（托盘菜单）逐窗下发到 `IManagedPanelWindow.SetLocked`。没实现的面板照常自管，宿主跳过它们。

### IManagedPanelWindow —— 纳管的窗口登记卡

| 成员 | 签名 | 说明 |
|---|---|---|
| `Title` | `string` | 窗口显示名，注册表里给人看。Window 子类直接复用 `Window.Title`，不用另写 |
| `Locked` | `bool` | 当前是否锁定，实时返回（别缓存旧值） |
| `Bounds` | `PanelBounds` | 落点与大小（屏幕坐标 DIP）。`record PanelBounds(double X, double Y, double Width, double Height)` |
| `SetLocked` | `void (bool locked)` | 宿主下发锁定/解锁。实现就是写回 locked 设置键——状态通报、落盘、重摆全在宿主设置链上自动完成 |

窗口侧实现只要几行：

```csharp
// 窗口类声明：class MyPanelWindow : Window, IManagedPanelWindow
public bool Locked => _applied.Locked;
public PanelBounds Bounds => new(Left, Top, Width, Height);
public void SetLocked(bool locked) => _writeSetting("locked", locked ? "true" : "false");
```

插件侧把窗口交出去（收起时返回空数组）：

```csharp
public sealed class MyPanelPlugin : IDesktopPanelPlugin, ILockablePanelPlugin
{
    private MyPanelWindow? _window;

    public IReadOnlyList<IManagedPanelWindow> ManagedWindows => _window is null ? [] : [_window];
}
```

### 锁钮通用推荐实现（桌面挂件都适用）

桌面挂件类插件（桌面频谱、辉光管时钟这类贴桌面的面板 DLL）**一般都应提供锁定控件**，并实现 `ILockablePanelPlugin` 把窗口交给宿主注册表——托盘的「锁定全部挂件 / 解锁全部挂件」才罩得住，行为也和系统自带挂件一致。以下交互是频谱、辉光管时钟在用的同款，新面板直接照抄：

1. **锁钮**：34×34 圆钮（`CornerRadius 17`）浮在窗口顶部的独立钮行（行高 42，钮不压内容），Segoe MDL2 Assets 图标：锁定 `\uE785`、未锁 `\uE72E`。
2. **显隐只归窗口 hover 管**：窗口 `MouseEnter` → `Opacity = 1`，`MouseLeave` → `Opacity = 0`。锁定状态**不要**半透明常驻——鼠标不在面板上就该完全隐藏。锁钮自己的 MouseEnter/Leave 别掺和透明度，否则鼠标在面板里移进移出锁钮会闪烁。
3. **ApplyConfig 别拍灭悬停中的钮**：写 `_lockButton.Opacity = IsMouseOver ? 1 : 0;`。
4. **锁定语义 = 死面板**：拖动 return、右键菜单不弹、双击这类面板交互全部停掉；解锁靠悬停出现的锁钮。**无边框窗还要把缩放一并锁死**：锁定时 `ResizeMode = NoResize` 且 `WindowChrome` 的 `ResizeBorderThickness` 清零，解锁恢复——缩放热区在 native 层的 WM_NCHITTEST 生效，WPF 鼠标事件拦不住，只挡事件的话锁定后照样能拖边缩放。点击穿透按下一节做，不要裸上 `WS_EX_TRANSPARENT`：不轮询锁钮就会把锁钮一起透掉。
5. **点击锁钮**：`args.Handled = true` 截住冒泡（不然点锁会触发拖动），然后写反 locked 的值。
6. **状态存设置键**：`locked`（Flag，默认 false）。走设置链的好处：宿主自动收到通报（窗口注册表跟着更新）、落盘跨重启、设置页可见。

```csharp
private readonly TextBlock _lockIcon = new()
{
    FontFamily = new FontFamily("Segoe MDL2 Assets"),
    FontSize = 14,
    Foreground = Brushes.White,
    HorizontalAlignment = HorizontalAlignment.Center,
    VerticalAlignment = VerticalAlignment.Center,
    TextAlignment = TextAlignment.Center
};
private readonly Border _lockButton;

// 构造器里：
_lockButton = new Border
{
    Width = 34,
    Height = 34,
    CornerRadius = new CornerRadius(17),
    Background = new SolidColorBrush(Color.FromArgb(0xBE, 0x20, 0x20, 0x24)),
    BorderBrush = new SolidColorBrush(Color.FromArgb(0x24, 0xFF, 0xFF, 0xFF)),
    BorderThickness = new Thickness(1),
    Child = _lockIcon,
    Cursor = Cursors.Hand,
    Opacity = 0
};
_lockButton.MouseLeftButtonDown += (_, args) =>
{
    args.Handled = true;   // 截住冒泡，别触发拖动
    _writeSetting("locked", _applied.Locked ? "false" : "true");
};

// 窗口级悬停显隐：
MouseEnter += (_, _) => _lockButton.Opacity = 1;
MouseLeave += (_, _) => _lockButton.Opacity = 0;

// ApplyConfig 里换图标，不拍灭悬停中的钮：
_lockIcon.Text = config.Locked ? "\uE785" : "\uE72E";
_lockButton.Opacity = IsMouseOver ? 1 : 0;
```

无边框窗的锁定双保险（构造器里建一次 chrome，`ApplyConfig` 里按锁定状态切换）：

```csharp
// 构造器里：无边框窗的缩放热区全靠 WindowChrome，实例存字段才有得切。
_chrome = new WindowChrome
{
    CaptionHeight = 0,
    ResizeBorderThickness = new Thickness(8),
    GlassFrameThickness = new Thickness(0),
    CornerRadius = new CornerRadius(0),
    UseAeroCaptionButtons = false
};
WindowChrome.SetWindowChrome(this, _chrome);

// ApplyConfig 里：两个都切，任一生效窗口就缩不动。
ResizeMode = config.Locked ? ResizeMode.NoResize : ResizeMode.CanResize;
_chrome.ResizeBorderThickness = config.Locked ? new Thickness(0) : new Thickness(8);
```

### 点击穿透推荐实现（带透明区的桌面挂件建议加入）

桌面挂件通常有透明空白，建议给这类插件加一个 `clickThrough` 设置，并把生效条件绑在「锁定 + 没有背景板」上：

- 未锁：用户还要拖动、开右键菜单，不能穿透。
- 已锁但背景板还在：背景板是视觉控件，整窗穿透会让它变成一块点不到的装饰，建议只在无背景板时生效。
- 锁定且无背景板：空白区域透给桌面，锁钮仍可点。

设置项照这个声明，默认关，别默认开：

```csharp
new("clickThrough", "点击穿透", "锁定后、无背景板时，点空白直接落到桌面，锁钮仍可点", PluginSettingType.Flag, "false"),
```

实现方式：整窗挂 `WS_EX_TRANSPARENT`，不要用 `WM_NCHITTEST` 返回 `HTTRANSPARENT`。后者只在同线程内向下递，桌面其它进程收不到。`WS_EX_TRANSPARENT` 会让整窗不接鼠标，所以每 20ms 用 `GetCursorPos` 看一次光标；落在锁钮上就临时摘掉样式，其余时间保持穿透。

以下可直接抄（工程需开 `UseWPF`）：

```csharp
// 桌面挂件共用的点击穿透开关。整窗挂 WS_EX_TRANSPARENT，
// 光标移到锁钮这类必须能点的控件上时临时摘掉，其余区域全透。
using System.Runtime.InteropServices;
using System.Windows;
using System.Windows.Interop;
using System.Windows.Threading;

internal static class PanelClickThrough
{
    private const int GwlExStyle = -20;
    private const int WsExTransparent = 0x00000020;

    public static void Attach(Window window, Func<Point, bool> isInteractive, Func<bool> enabled)
    {
        var handle = new WindowInteropHelper(window).EnsureHandle();

        var timer = new DispatcherTimer(DispatcherPriority.Input)
        {
            Interval = TimeSpan.FromMilliseconds(20)
        };

        var transparent = false;

        void Apply(bool on)
        {
            if (on == transparent) return;

            transparent = on;
            var style = GetWindowLong(handle, GwlExStyle);
            style = on ? style | WsExTransparent : style & ~WsExTransparent;
            SetWindowLong(handle, GwlExStyle, style);
        }

        timer.Tick += (_, _) =>
        {
            if (!enabled())
            {
                Apply(false);
                return;
            }

            if (!GetCursorPos(out var cursor))
            {
                Apply(true);
                return;
            }

            var local = window.PointFromScreen(new Point(cursor.X, cursor.Y));
            Apply(!isInteractive(local));
        };

        window.Loaded += (_, _) => timer.Start();
        window.Closed += (_, _) =>
        {
            timer.Stop();
            Apply(false);
        };
    }

    [StructLayout(LayoutKind.Sequential)]
    private struct NativePoint
    {
        public int X;
        public int Y;
    }

    [DllImport("user32.dll")]
    private static extern bool GetCursorPos(out NativePoint point);

    [DllImport("user32.dll", EntryPoint = "GetWindowLongW")]
    private static extern int GetWindowLong(IntPtr hwnd, int index);

    [DllImport("user32.dll", EntryPoint = "SetWindowLongW")]
    private static extern int SetWindowLong(IntPtr hwnd, int index, int value);
}
```

窗口侧接上：

```csharp
// 构造器里挂一次；回调每次读最新状态，不用在 ApplyConfig 里手动开关。
PanelClickThrough.Attach(this, HitLockButton, () => _applied.Locked && _applied.ClickThrough && !_applied.ShowFrame);

// 锁钮的命中区。窗口内坐标，别用屏幕坐标。
private bool HitLockButton(Point point)
{
    if (_lockButton.Visibility != Visibility.Visible) return false;

    var origin = _lockButton.TranslatePoint(new Point(0, 0), this);
    return new Rect(origin, _lockButton.RenderSize).Contains(point);
}
```

几个容易踩的点：

- **没有锁钮就别整窗穿透**。锁定 + 穿透后整窗不接鼠标，用户只能去设置页或托盘「全部解锁」；先把锁钮补上，再让 `clickThrough` 可关。
- **锁钮右键菜单也要接**。整窗穿透时只有锁钮区域会临时恢复鼠标，锁定后还想开关穿透/背景框，就让锁钮处理 `MouseRightButtonUp`。
- **别在未锁时穿透**。面板还要拖动、开设置；用户开了穿透却发现拖不动，会以为坏了。
- **背景板关掉才透**。有背景板时整块都是视觉控件，透掉后右键菜单和空白拖拽都找不到入口。
- **不要用 `WM_NCHITTEST` + `HTTRANSPARENT` 替代**。它只在同线程内递，桌面别的进程收不到，实测不可靠。

### 固定于桌面推荐实现（全部桌面挂件建议加入）

桌面挂件通常有两种常用摆放层级：**置顶浮窗**或**固定于桌面底层**（贴在壁纸上方、所有工作窗口之下，绝不遮挡浏览器或游戏）。

1. 设置项声明 `pinToDesktop`（默认关），并给 `topmost` 加上 `ShowWhen: "pinToDesktop=false"`，开启固定于桌面时自动收起置顶开关避免冲突：

```csharp
new("pinToDesktop", "固定于桌面", "贴在桌面底层，不遮挡其他窗口", PluginSettingType.Flag, "false"),
new("topmost", "窗口置顶", "", PluginSettingType.Flag, "true", null, null, null, "pinToDesktop=false"),
```

2. 实现方式：在 `SourceInitialized` 挂 `WM_WINDOWPOSCHANGING` hook，开启时把 `WindowPos.HwndInsertAfter` 强制改为 `HWND_BOTTOM (1)` 并附带 `SWP_NOACTIVATE`，同时置 `Topmost = false` 并调一次 `SetWindowPos(handle, HWND_BOTTOM, ..., SWP_NOMOVE | SWP_NOSIZE | SWP_NOACTIVATE)`。这样无论点击还是切窗都不会把挂件抬到工作窗口前面。

### ILyricsPanelPlugin —— 歌词显示面板（继承 IDesktopPanelPlugin，可选升级）

| 成员 | 签名 | 触发时机 |
|---|---|---|
| `OnLyricsFrame` | `void (LyricsPanelFrame)` | 宿主约 60 帧推一次；UI 线程；暂停、没词、没歌也推 |

`LyricsPanelFrame` 字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| `Playing` | `bool` | 当前是否在播；暂停时宿主照推，插件把画面冻在原地 |
| `HasTrack` | `bool` | 有没有在播的歌；没歌时 `Document` 为 null |
| `Document` | `LyricDocument?` | 手上的词；只在换词、换源、改偏移时换成新对象 |
| `LineIndex` | `int` | 当前行进到第几行；`-1` 表示还没进第一行（前奏或没词） |
| `Position` | `double` | 绝对播放秒数，已含偏移插件给的偏移 |
| `Elapsed` | `double` | 当前行已经唱了几秒 |

实现规矩：

1. **按引用判断要不要重排**：`Document` 只在换词、换源、改偏移时换新对象，引用没变就只改进度和文字，别逐帧深比或重建控件。
2. **这个回调每帧都过，要轻**：文本、扫描位置这类每帧能就地改的就地改；量字、重排只在 `Document` 引用变化时做。
3. **桌面歌词卡收起不代表没帧**：只要还装着歌词面板插件，宿主就常开计时器照推，别假设"没卡就没帧"。
4. **面板窗口照桌面面板的规矩来**：摆、收、锁走 `IDesktopPanelPlugin` / `ILockablePanelPlugin`；官方 `lyrics-panel` 是现成参考——780×420 透明窗、多行同屏、当前行放大居中、逐字扫描、邻行淡出、弹簧滚动、间奏点点。

### IOpenSourcePlugin —— 开源声明

| 成员 | 签名 | 触发时机 |
|---|---|---|
| `OpenSourceNotices` | `IReadOnlyList<OssNotice>` | 静态声明；宿主汇总进「开源许可」窗口的插件分组 |

引入第三方开源库必须声明（库名/版本/协议/主页/用途）；SDK 包和系统运行时不用声明。一个库一条 `OssNotice`，示例：

```csharp
public sealed class MySpectrumPlugin : IRadioPlugin, IOpenSourcePlugin
{
    // Id / Name / Description / Version / Settings / Initialize 照基座写

    public IReadOnlyList<OssNotice> OpenSourceNotices { get; } =
    [
        new("NAudio", "3.1.0", "MIT",
            "https://github.com/naudio/NAudio",
            "实时频谱采样")
    ];
}
```

| 字段 | 填什么 |
|---|---|
| `Name` | 库的项目名，不写 DLL 文件名 |
| `Version` | 插件实际使用的版本，和 NuGet / 包内版本一致 |
| `License` | SPDX 标识符，如 `MIT`、`Apache-2.0`、`LGPL-2.1+` |
| `Url` | 项目主页或源码仓库 |
| `Usage` | 一句话说这个库在插件里干什么，别写“使用了该库”这种空话 |

### ILegalNoticePlugin —— 隐私政策与使用协议（可选）

| 成员 | 签名 | 触发时机 |
|---|---|---|
| `PrivacyPolicy` | `string?`（默认 `null`） | 宿主在「设置 → 关于 → 隐私政策」末尾动态汇总已安装插件的隐私声明，并在插件设置页底部显示「隐私政策」按钮 |
| `TermsOfUse` | `string?`（默认 `null`） | 宿主在插件设置页底部显示「使用协议」按钮 |

两个属性均支持 Markdown，返回 `null` 或空白表示不声明该项；不涉及联网或数据处理的纯本地插件完全可以不实现此接口。

```csharp
public sealed class MyOnlinePlugin : IRadioPlugin, ILegalNoticePlugin
{
    public string PrivacyPolicy =>
        """
        - **网络请求**：将当前查询关键词发送到示例公开接口，不携带个人身份信息。
        - **本地缓存**：结果仅保存在本机。
        """;

    public string TermsOfUse =>
        """
        - 本插件为第三方辅助工具，数据版权归对应平台及原作者所有，仅供个人学习与欣赏使用。
        """;
}
```

- **已安装后生效**：主程序只会在插件加载后将其 `PrivacyPolicy` 拼进隐私政策弹窗，卸载后自动移除。
- **安装前弹窗确认**：安装前插件 DLL 尚未下载，若需在用户点击「安装」时弹窗请用户阅读并同意，请在仓库清单 `plugins.json` 的对应条目中同时填写可选字段 `termsOfUse` / `privacyPolicy`（同样支持 Markdown）；未填写的插件直接安装不弹窗。

## 三、宿主给你的能力：IPluginContext

`Initialize` 时由宿主提供。它是插件与宿主之间**公开的 API 通道**：插件应通过它访问宿主提供的功能，不应依赖宿主内部实现或未公开接口。

| 方法 | 签名 | 说明 |
|---|---|---|
| `GetSetting` | `string (string key)` | 读本插件某设置项当前值；没配过返回默认值 |
| `SetSetting` | `void (string key, string value)` | 写本插件设置项：宿主负责进内存、落盘、同步设置页控件，写完喊插件重走一遍（桌面面板重摆）。给面板上直接改设置的入口用（锁钮、右键菜单） |
| `GetCoverImage` | `byte[]? ()` | 当前播放封面原始字节（PNG/JPEG），没在播返回 null |
| `GetCoverAccent` | `string? ()` | （v1.4.0 新增）当前播放封面的主强调色 hex（如 `#8BB4F6`），由宿主按直方图统一提取并缓存；无封面或旧宿主返回 null |
| `GetThemeAccent` | `string ()` | 主程序当前配色的强调色，带 # 的 hex（如 `#7DD3FC`） |
| `GetThemePalette` | `ThemePalette? ()` | （v1.4.1 新增）主程序当前生效主题的完整色盘快照（明暗标记 + 底色/面板/文字/强调/边框），供桌面组件做「跟随程序主题」实时换装；换主题时宿主会自动广播 `RefreshPanel()`；旧宿主默认返回 null |
| `GetPlayback` | `PlaybackInfo? ()` | （v1.4.0 新增）当前播放快照（曲名、歌手、专辑、进度与总时长）；无会话或旧宿主返回 null |
| `SendMediaCommand` | `void (MediaCommand command, double? seekSeconds = null)` | （v1.4.0 新增）向当前系统媒体会话下发播控指令（`PlayPause` / `Previous` / `Next` / `Seek`） |
| `GetHostControlState` | `HostControlState? ()` | （v1.6.0 新增）获取主程序当前壁纸、演出与播放器跳转能力状态快照；旧宿主默认返回 null |
| `SendHostCommand` | `void (HostControlCommand command)` | （v1.6.0 新增）向主程序下发壁纸或演出控制指令（`ToggleWallpaperPause` / `ToggleWallpaperAudio` / `ExitWallpaper` / `ToggleShow` / `ToggleShowPause`）；旧宿主默认空实现 |
| `ReadAudioSpectrum` | `bool (Span<float> destination)` | （v1.4.0 新增）读取系统默认输出设备的实时音频频谱电平（0–1），按对数频率划分为 `destination.Length` 个频段；宿主按需启停并多插件共享同一份 FFT 结果，有有效音频信号返回 `true`，静音或旧宿主返回 `false` |
| `Log` | `void (string message)` | 写主程序日志，带插件 Id 前缀 |

### 异常与日志

1. **别连累宿主**。宿主调你的方法都有异常兜底（歌词源挂了算"没找到"，不影响别的源），但兜底是为了容错，不是让你随便抛——能自己处理的自己处理，该失败就失败并给出人话消息。
2. **别吞掉影响功能的异常**。下载失败、解析失败这类必须让宿主知道的错误，抛出去或返回失败状态，静默吞掉只会让用户看到"没反应"。
3. **日志走 `context.Log`**，别自己写文件、别 `Console.WriteLine`。宿主日志带你的插件 Id 前缀，用户能在日志页直接看到。
4. **日志和异常消息里不得出现敏感信息**：Cookie、Token、API Key、完整 URL 里的凭据参数一律脱敏。
5. 插件健康状态、禁用、恢复、UI 呈现全部由宿主判断和展示，插件不做自我健康上报。

`PluginException` 用来抛「该让用户看到原因」的业务失败，宿主直接把 `Message` 显示给用户：

```csharp
throw new PluginException("这个字幕文件里没有可用的歌词行");
```

不要把原始异常、堆栈、Cookie、Token 拼进消息；那些走日志或直接保留异常链，别拿来当用户提示。

### 线程与异步

1. 所有异步接口（`Async` 后缀）在宿主的后台上下文调用，耗时操作随便做；**唯一保证 UI 线程的是 `RefreshPanel`**——它常被用来直接操作 WPF 窗口。
2. 除此之外不要假设回调线程：歌词提交可能在任意线程到达宿主（宿主自己会切回 UI 线程落地），你的内部状态自己保证线程安全。
3. 不要阻塞异步调用（`.Result`、`.Wait()`），要等就用 `await`。
4. 宿主给你的对象（context、sink、progress）不承诺线程安全，多线程使用请自行协调；你的内部并发（同时搜多个源、并行下载分片）自己管理。

## 四、数据记录

| 记录 | 字段 | 用在哪 |
|---|---|---|
| `PluginSetting` | Key, Label, Description, Type, DefaultValue, Choices?, Group?, GroupHint?, ShowWhen?, Category | 设置项声明（见下节） |
| `SourceVideo` | Id, Title, Author, CoverUrl?, Duration | 视频搜索结果 |
| `SourcePart` | Id, Page, Title, Duration | 一集；单集视频也有一条，Id 是这集的身份 |
| `DownloadedVideo` | Path, Quality | 下载结果，宿主拿 Path 建场景 |
| `QrLoginSession` | Key, Url, QrPng | 一次登录会话，QrPng 是二维码 PNG 字节 |
| `QrLoginResult` | State, Credential?, Message | 轮询结果；成功时 Credential 可直接存 |
| `QrLoginState` | Waiting / Scanned / Expired / Success / Failed | 扫码状态 |
| `LyricRequest` | Title, Artist, Album, DurationSeconds?, PlaybackSourceId?, CanonicalTitle?, CanonicalArtist?, CanonicalAlbum?, AppleSongId? | 换歌广播的请求；可选字段见歌词源一节，不用可以不管。请求没有独立 ID 字段——每次广播的 sink 就是请求句柄，时效性靠它（见歌词时效性一节） |
| `LyricDocument` | Lines, Source | 一首歌的歌词，行已按时间排好，Source 是给人看的来源名。**宿主不拿 Source 当来源身份**：一个插件就是一个来源，身份就是插件的 `Id`，所以不需要另设 ProviderId |
| `LyricLine` | Start, End, Text, Translation?, Romanization?, Words, Background? | 一行歌词（秒）；译文/音译没有就是 null；Background 是同一句的背景和声，没有就是 null |
| `LyricBackground` | Text, Words | 背景和声：主行下面单独一行小字，Words 是它自己的逐字时间，为空说明只对到行级 |
| `LyricWord` | Start, End, Text | 逐字的一片；Words 为空说明整行只对到行级 |
| `LyricsPanelFrame` | Playing, HasTrack, Document?, LineIndex, Position, Elapsed | 歌词面板的一帧快照，见 `ILyricsPanelPlugin` |
| `ThemePalette` | IsLight, Background, Panel, PanelAlt, Text, Muted, Accent, Border | 主程序当前生效主题的色盘快照，由 `IPluginContext.GetThemePalette()` 返回，颜色均为带 `#` 的 hex |
| `PlaybackInfo` | HasSession, IsPlaying, Title, Artist, Album, PositionSeconds, DurationSeconds | 当前播放曲目快照，由 `IPluginContext.GetPlayback()` 返回 |
| `MediaCommand` | PlayPause / Previous / Next / Seek | 播控指令枚举，配合 `IPluginContext.SendMediaCommand` 使用 |
| `HostControlState` | WallpaperActive, WallpaperPaused, WallpaperAudioEnabled, WallpaperTitle, ShowEnabled, ShowPaused, CanSeek | （v1.6.0 新增）主程序壁纸、演出与播放器跳转能力状态快照，由 `IPluginContext.GetHostControlState()` 返回 |
| `HostControlCommand` | ToggleWallpaperPause / ToggleWallpaperAudio / ExitWallpaper / ToggleShow / ToggleShowPause | （v1.6.0 新增）壁纸与演出控制指令枚举，配合 `IPluginContext.SendHostCommand` 使用 |
| `IShowPanelPlugin` | ShowHosted, CreateShowPanel() | （v1.5.0 新增）向桌面演出舞台提供嵌入式面板（配套 `IShowPanel` / `IShowPanelStyle` / `IShowPanelAccent` / `IShowPanelRefresh` / `ILyricsShowPanel`） |
| `OssNotice` | Name, Version, License, Url, Usage | 一条开源致谢 |

## 五、设置项模型（PluginSetting）

值统一按字符串存，宿主按 `Type` 渲染控件：`Text` 文本框、`Flag` 开关、`Choice` 下拉（配 `Choices`）、`Color` 调色板（宿主画色块按钮 + 取色窗）、`Folders` 多目录列表（支持添加多个本地目录与逐项移除，以分号/换行持久化）。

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
| `Category` | 类别：`Normal`（默认）走常规分组；`Developer` 归宿主统一收进「开发者选项」抽屉 |

**开发者选项**：调试开关、日志开关、排查工具这类不该和日常设置混在一页的项，声明 `Category: PluginSettingCategory.Developer`。宿主**不把它们渲染进插件设置页**，而是收进开发者选项小窗（关于页连点五次开发者名字进入），跟宿主自己的全局开发开关摆在一起。插件卸载或没装，它的开发者选项就跟着消失——这段 UI 不用插件自己画，复用宿主小窗的标准行布局。

**注意坑**：record 主构造 10 个参数，带 `Choices` 又要分组时 `Group` 必须紧跟数组（第 7 位），多塞一个 null 会把 `Group` 顶成 null，抽屉被切断。

### 敏感设置

Cookie、Token、API Key、Session、登录凭据都算敏感数据。契约要求：

1. **别混进普通展示设置**。扫码登录的凭据走 `ILoginPlugin` 的 `Credential`，存到你自己的设置键里就行（B站插件的做法）；不要让凭据出现在 `Label`/`Description` 这类会被直接展示的字段里。
2. **宿主现状如实说明**：设置值按字符串明文存在用户本机的 `settings.json`，宿主目前不提供加密存储。放本机登录凭据是可接受的（和浏览器一个级别），但你要知道这个水位。
3. **不进日志**：凭据、Token、带凭据参数的完整 URL 不出现在 `context.Log`、异常消息和任何诊断输出里。
4. **别假设凭据永久有效**。失效就引导用户重新登录（走你自己的 `ILoginPlugin`），把失效当正常流程处理，不要当成异常炸给用户。

## 六、预留扩展点

**加新能力的规矩**：新增一个能力接口 = 加**可选**接口，不牵动契约版本，老插件照样装；给已有接口加**带默认实现**的成员（如基座的 `Shutdown`）也是非破坏性变更，老插件不用重编；改已有接口签名、删成员、加抽象成员（逼所有人实现）= 契约版本加一（`src/Directory.Build.props` 单一来源），全部插件重编。

**兼容性规则**：

1. 插件声明依赖的契约版本写在程序集上（SDK build targets 自动注入），宿主声明自己支持的版本，两边对不上在实例化前直接拒载——老宿主不会加载新契约插件，新宿主加载老契约插件按老契约对待。
2. 能力接口是可选的：宿主用类型检测（`is IVideoSourcePlugin`）逐个探测，检测不到就当这个插件没有该能力。**插件侧同理**：不要假设宿主一定会调你的某个能力方法，也不要假设其他插件存在。
3. 非破坏性扩展（加可选接口、加默认实现成员）不升版本；宿主对老插件永远保持这些行为不变。

当前预留的能力位（接口已在契约里、宿主已接线，随时可以新写插件占上）：

- **视频源**：`IVideoSourcePlugin` / `IVideoPanelPlugin` —— 任意网站视频搜索下载
- **歌词源**：`ILyricsPlugin` —— 任意歌词站，广播来了自己决定找不找
- **字幕导入**：`ILyricsImporter` —— 声明扩展名就自动路由文件
- **时间轴偏移**：`ILyricsTimingPlugin` —— 宿主按 `OffsetSeconds` 整体平移歌词（官方 `lyrics-offset` 在用）
- **扫码登录**：`ILoginPlugin` —— 需要登录态的插件（B站在用）
- **桌面面板**：`IDesktopPanelPlugin` —— 频谱、氛围灯等常驻装饰窗
- **歌词面板**：`ILyricsPanelPlugin` —— 宿主按帧推进度，插件自己画多行歌词（官方 `lyrics-panel` 在用）
- **位置锁定与窗口注册**：`ILockablePanelPlugin` —— 面板窗口进宿主窗口注册表，支持全体锁定下发（频谱、辉光管时钟在用）
- **登录态复用**：`IPluginContext` 暂无跨插件凭据共享；需要登录的插件各自实现 `ILoginPlugin`

**硬边界**（不是预留，是禁止）：摸宿主内部对象、自由写文件系统、注入界面控件、常驻后台、抢 Id。详见 sdk/README.md「插件不允许干什么」。

**边界要说透的一句**：插件以 DLL 方式跑在主程序进程里，API 契约只能约束遵守规范的插件，无法限制恶意插件访问进程权限范围内的资源。宿主通过 MD5 校验和信任登记检查插件包的完整性与用户信任状态——这属于**加载前的信任检查机制，不是运行时安全隔离**：校验对不上能拦住被篡改的包，但拦不住一个用户主动信任的恶意插件做它权限内的事。当前没有进程隔离和沙箱。

## 七、示例

全部示例对齐本文档的真实 API，可直接抄作骨架。完整能跑的工程参考仓库里的官方插件（歌词、B站、频谱）。

### 1. 插件骨架：初始化 + 设置声明

```csharp
public sealed class MyPlugin : IRadioPlugin
{
    private IPluginContext? _context;

    public string Id => "my-plugin";
    public string Name => "我的插件";
    public string Description => "一句话说明";
    public string Version => "1.0.0";

    // 声明设置项，宿主设置页自动画控件；Group 把相邻同名组收进一个抽屉
    public IReadOnlyList<PluginSetting> Settings =
    [
        new("enabled", "启用", "总开关", PluginSettingType.Flag, "false"),
        new("mode", "模式", "换个玩法", PluginSettingType.Choice, "fast",
            new[] { "fast", "pretty" }, "外观", null, null),
        new("color", "颜色", "选了自定义才出现", PluginSettingType.Color, "#7DD3FC",
            null, "外观", null, "mode=pretty"),
    ];

    public void Initialize(IPluginContext context) => _context = context;
}
```

`ShowWhen` 的格式是 `"key=值"`：本例只有模式选 `pretty` 时颜色项才出现。

### 2. 歌词源：找词、提交、响应取消

```csharp
public sealed class MyLyricsPlugin : IRadioPlugin, ILyricsPlugin
{
    public async Task<bool> OnTrackChangedAsync(LyricRequest request, ILyricsSink sink,
        CancellationToken cancellationToken)
    {
        // 取消令牌一路传给网络层，切歌时宿主会取消它，别让它空转
        var response = await _http.GetAsync(BuildQuery(request), cancellationToken);
        var lines = Parse(response, cancellationToken);

        if (lines.Count == 0) return false;   // 没找到就说没找到，别硬凑

        // 只往本次调用传进来的 sink 提交；切歌后宿主会按序号丢弃过期提交
        sink.Submit(new LyricDocument(lines, "我的歌词源"));
        return true;
    }
}

// LyricDocument 的行按时间排好；整行歌词 Words 给空数组
var line = new LyricLine(startSeconds, endSeconds, "一行歌词", Translation: null,
    Romanization: null, Words: []);
```

要点：返回 `true` 只表示交了，宿主可能因为切歌丢弃它；收到取消别再提交旧请求的结果。

### 3. 下载：交付、清理、不覆盖

```csharp
public async Task<DownloadedVideo> DownloadAsync(SourceVideo video, string targetDirectory,
    IProgress<double>? progress, CancellationToken cancellationToken)
{
    // 开工前就挑一个不冲突的最终文件名，别等下载完才发现要覆盖别人的文件
    var path = UniquePath(Path.Combine(targetDirectory, $"{video.Id}.mp4"));
    var temp = path + ".part";

    try
    {
        // 分段下载到临时文件，进度按 0~1 报；取消令牌传进读流
        await DownloadToFile(temp, video, progress, cancellationToken);

        // 落地用不覆盖的 Move：万一挑名到落地之间目录里冒出了同名文件
        //（用户手动放的、并发的另一趟下载），Move 抛 IOException，重新挑名再试
        try
        {
            File.Move(temp, path);
        }
        catch (IOException)
        {
            path = UniquePath(path);
            File.Move(temp, path);
        }
    }
    catch (OperationCanceledException)
    {
        Cleanup(temp);           // 取消：删半成品，原样抛给宿主，宿主显示"已取消"
        throw;
    }
    catch
    {
        Cleanup(temp);           // 失败（含重挑名仍冲突）：清理现场再抛，消息展示给用户
        throw;
    }

    return new DownloadedVideo(path, "1080P");
}

// 往后加序号挑一个不存在的名字。File.Exists 和真正写入之间仍有竞态窗口，
// 所以最终落地靠不覆盖 Move 兜底，这里只负责尽量少走 IOException 分支
static string UniquePath(string path)
{
    var candidate = path;
    for (var n = 1; File.Exists(candidate); n++)
        candidate = Path.Combine(
            Path.GetDirectoryName(path)!,
            $"{Path.GetFileNameWithoutExtension(path)}-{n}{Path.GetExtension(path)}");
    return candidate;
}
```

### 4. 生命周期收尾：Shutdown 幂等

```csharp
public sealed class MyPanelPlugin : IRadioPlugin, IDesktopPanelPlugin
{
    private IPluginContext? _context;
    private MyWindow? _window;

    public void RefreshPanel()
    {
        var enabled = _context!.GetSetting("enabled") == "true";
        if (enabled && _window is null) { _window = new MyWindow(); _window.Show(); }
        else if (!enabled && _window is not null) { _window.Close(); _window = null; }
    }

    // 宿主卸载/重载前调一次：关窗口、停后台任务、放手里的引用
    // 可能被调多次，关过的窗口再 Close 不会有事，天然幂等
    public void Shutdown()
    {
        _window?.Close();
        _window = null;
        _context = null;   // 别让宿主对象被你攥着不放，上下文回收要靠这个
    }
}
```

禁用插件不用等 `Shutdown`：用户关开关后宿主再调的 `RefreshPanel` 就是收走窗口的信号。

### 5. 用上下文：读设置、写日志

```csharp
public void RefreshPanel()
{
    var accent = _context!.GetThemeAccent();          // 主程序强调色，"#7DD3FC" 这样的 hex
    var cover = _context.GetCoverImage();             // 当前封面字节，没在播是 null
    var mode = _context.GetSetting("mode");           // 读自己的设置，没配过返回默认值

    _context.Log($"面板按 {mode} 摆好了");             // 走宿主日志，带插件 Id 前缀
    _context.SetSetting("mode", "pretty");            // 面板上的入口改设置用，写完宿主会喊你重摆
}
```
