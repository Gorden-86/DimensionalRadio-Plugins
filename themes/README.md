# 次元电台样式包制作指南

样式包是纯静态资源包，**不需要写代码、不含 DLL**，打成一个 `.zip` 就能在插件中心安装，并在「设置 → 外观」里一键切换。

切换任意样式包时，主程序会自动：
- 应用整套界面配色与明暗标题栏；
- 铺开背景图并替换左侧导航自定义图标（如果包里提供了）；
- 向所有已加载的桌面挂件广播主题色盘（`GetThemePalette()`），开启「跟随程序主题」的频谱、媒体卡片、动态天气、性能监视器会同步换色。

---

## 一、纯配色 vs 完整主题（统一 `.zip`，外观页自动归类）

插件中心统一归在「样式包」分类下，打包格式完全一致（都是 `.zip` 内含一个 `theme.json`）。安装后，「设置 → 外观」会按包里的实际内容自动归位：

| 类型 | 包内内容 | 在「设置 → 外观」里的展示 |
|---|---|---|
| **纯配色样式包** | 只有 `theme.json`（仅配 `colors`） | 自动归入上方「配色方案」区，显示紧凑迷你窗口色盘卡 |
| **完整主题样式包** | `theme.json` + 背景图（`background`）和/或导航图标（`icons`），可选 `preview` 缩略图 | 自动归入下方「样式包」区，显示 16:9 缩略图大卡与「背景图 / 图标」标签 |

---

## 二、ZIP 目录结构

把 `theme.json` 直接放在压缩包根目录（不要再多套一层同名文件夹）：

```text
my-theme.zip
├── theme.json          # 必填，清单与配色
├── bg.jpg              # 可选，主窗口背景图
├── preview.jpg         # 可选，外观页卡片缩略图（不填则自动用 bg.jpg）
└── icons/              # 可选，左侧导航自定义图标（建议 32×32 或 64×64 透明 PNG）
    ├── home.png
    ├── nowplaying.png
    ├── library.png
    ├── plugins.png
    └── settings.png
```

安全边界：所有相对路径必须落在样式包目录内，越界路径（如 `../`）或不存在的文件会被自动忽略。

---

## 三、`theme.json` 字段说明

```json
{
  "name": "暮光樱粉",
  "version": "1.0.0",
  "author": "你的名字",
  "background": "bg.jpg",
  "preview": "preview.jpg",
  "icons": {
    "home": "icons/home.png",
    "nowplaying": "icons/nowplaying.png",
    "library": "icons/library.png",
    "plugins": "icons/plugins.png",
    "settings": "icons/settings.png"
  },
  "colors": {
    "BgBrush": "#141118",
    "PanelBrush": "#1E1924",
    "PanelAltBrush": "#282230",
    "TextBrush": "#F5EFF7",
    "MutedBrush": "#A499AD",
    "AccentBrush": "#F48FB1",
    "AccentSoftBrush": "#2AF48FB1",
    "BorderBrush": "#352C40",
    "DangerBrush": "#E57373",
    "OkBrush": "#81C784",
    "HoverBrush": "#14FFFFFF",
    "TrackBrush": "#1FFFFFFF",
    "ScrollThumbBrush": "#41374D",
    "ScrollThumbHoverBrush": "#564966",
    "OnAccentBrush": "#180E14"
  }
}
```

| 字段 | 必填 | 说明 |
|---|---|---|
| `name` | 是 | 显示在「设置 → 外观」里的名称 |
| `version` | 推荐 | 语义化版本号（如 `1.0.0`），与 `plugins.json` 保持一致以支持更新检测 |
| `author` | 否 | 作者名，留空显示「匿名」 |
| `colors` | 推荐 | 界面配色字典（见下表）。未声明的键自动沿用默认暗色值 |
| `background` | 否 | 主窗口背景图相对路径（JPG / PNG / WebP），铺满窗口并由主程序叠一层 `BgBrush` 柔暗层保证文字可读 |
| `preview` | 否 | 外观页缩略图相对路径；不填时自动回退使用 `background` |
| `icons` | 否 | 左侧导航栏自定义图标映射，只需填想替换的页面，未填的保持默认图标 |

---

## 四、15 个标准配色键（`colors`）

支持 `#RRGGBB` 或带透明度的 `#AARRGGBB`（WPF 标准十六进制格式）：

| 键名 | 用途 | 浅色主题注意事项 |
|---|---|---|
| `BgBrush` | 窗口主背景底色 | **决定明暗判定**：`R + G + B > 380` 时自动识别为浅色主题（同步浅色标题栏与桌面挂件浅色底板） |
| `PanelBrush` | 侧边栏、底栏与卡片底色 | 建议与 `BgBrush` 拉开轻微层次 |
| `PanelAltBrush` | 次级卡片、输入框与悬停抬升底色 | 比 `PanelBrush` 略深或略浅一阶 |
| `TextBrush` | 主正文与标题文字色 | 保证与 `BgBrush` / `PanelBrush` 对比度清晰 |
| `MutedBrush` | 辅助说明、副标题与次要图标色 | — |
| `AccentBrush` | 全局主强调色（选中胶囊、主按钮、进度条、桌面挂件主色） | — |
| `AccentSoftBrush` | 强调色淡底（导航选中底、标签徽章底），通常取 `AccentBrush` 加 `#26`~`#30` 透明度 | — |
| `OnAccentBrush` | 铺在 `AccentBrush` 上的文字/图标颜色（如主按钮、选中导航胶囊） | 亮色强调色配深字，深色强调色配白字 |
| `BorderBrush` | 卡片描边与分割线 | 浅色主题建议用低饱和淡灰 |
| `DangerBrush` | 删除、报错、冲突提示色 | — |
| `OkBrush` | 已安装圆点、成功状态色 | — |
| `HoverBrush` | 列表项与透明按钮悬停底色 | 暗色常用 `#14FFFFFF`，浅色常用 `#12000000` |
| `TrackBrush` | 进度条与滑块轨道底色 | 暗色常用 `#1FFFFFFF`，浅色常用 `#1A000000` |
| `ScrollThumbBrush` | 滚动条滑块默认色 | — |
| `ScrollThumbHoverBrush` | 滚动条滑块悬停色 | — |

---

## 五、左侧导航自定义图标键名（`icons`）

| 键名 | 对应页面 |
|---|---|
| `home` | 首页 |
| `nowplaying` | 正在播放 |
| `library` | 场景库 |
| `plugins` | 插件中心 |
| `settings` | 设置 |

建议规格：透明背景 PNG，尺寸 `32×32` 或 `64×64`（显示为 `16×16` DIP，高 DPI 下更清晰）。

---

## 六、本地预览与提交发布

### 本地测试
无需打包或重启，直接把解开后的文件夹放到本机样式包目录：

```text
%LocalAppData%\DimensionalRadio\themes\<你的样式包id>\theme.json
```

打开主程序进入「设置 → 外观」即可看到并即时切换。

### 提交到插件中心
1. 把上述文件打成 `.zip`（确保 `theme.json` 在 zip 根目录）。
2. 计算 zip 的 MD5：
   ```powershell
   certutil -hashfile my-theme.zip MD5
   ```
3. 在本仓库 `plugins.json` 中新增一条 `kind` 为 `"theme"` 的条目（不需要 `file` / `fileMd5` 字段）：
   ```json
   {
     "id": "theme-my-theme",
     "name": "暮光樱粉",
     "description": "柔和樱粉暗色配色，附带定制背景图与导航图标。",
     "author": "你的名字",
     "version": "1.0.0",
     "kind": "theme",
     "license": "Apache-2.0",
     "homepage": "https://github.com/你的仓库",
     "downloadUrl": "https://raw.githubusercontent.com/Gorden-86/DimensionalRadio-Plugins/main/packages/theme-my-theme.zip",
     "md5": "填32位小写MD5",
     "size": 123456
   }
   ```
4. 现有纯配色范例可直接参考本目录的 [`teal/theme.json`](teal/theme.json) 与 [`violet/theme.json`](violet/theme.json)。
