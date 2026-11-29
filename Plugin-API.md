# 插件 API 文档（v2）

dex 插件能用的全部 API 只有两个文件、几组类型，都在包 `com.xjtu.toolbox.plugin.api` 里：

```
PluginApi.kt   PluginApi / PluginEntry / Plugin / PluginPage / PluginTool / PluginContext
PluginUi.kt    界面树的全部节点与枚举（UiNode 及其子类）
```

- 宿主侧源文件：`plugin/api/src/main/java/com/xjtu/toolbox/plugin/api/`（在 [主仓库](https://github.com/xjtu-dzhz/dzhz) 里）。
- 插件仓库里的 `plugin-api/` 是**这两个文件的副本**，加进 `.gitignore` 了，构建时自动拉；刷新用 `./sync-api.sh`。**改 API 请改宿主仓库，别改副本。**
- 本文按 `dev` 分支核对（2026-11-28）：`PluginApi.kt`、`PluginUi.kt` 与宿主渲染层逐条对过。

---

## 兼容性约定

- 插件的 `apiVersion` 必须**完全等于** `PluginApi.VERSION`（现在 `2`），否则宿主拒装、拒加载。
- **v2 已冻结**：加**节点类型**不升这个数——旧插件根本不会引用新类，是安全的。但**给已有节点加字段要小心**：Kotlin 调用方省略默认参数时走的是合成构造器 `(参数…, int mask, DefaultConstructorMarker)`，多一个字段就换了 JVM 签名，已经编译好的旧插件会在构造时报 `NoSuchMethodError`（页面上是「插件页面渲染失败」）。想加能力优先做成包装节点（参考 `UiFillWidthNode`）。
- 方法签名只用 Android 框架类型（`Context` / `View` / `String` / `Int` / `Boolean` / `ByteArray`），不加 `suspend`、inline class、默认参数或 Kotlin 专属类型。改签名才需要升版本。
- 节点与字段「**只增不改**」。插件用了新版才有的节点或字段，就把清单里的 `minAppVersionCode` 提上去。

---

## PluginApi

```kotlin
object PluginApi {
    const val VERSION: Int = 2
    const val MANIFEST_ASSET: String = "plugin.json"
}
```

`VERSION` 是宿主能接受的插件 API 版本；`MANIFEST_ASSET` 是保留常量，宿主当前不读它（清单固定叫 `dzhz.plugin.json`，在 zip 根目录）。

---

## PluginEntry / Plugin

```kotlin
interface PluginEntry {
    fun create(context: PluginContext): Plugin
}

interface Plugin {
    fun pages(): List<PluginPage>
    fun tools(): List<PluginTool>
}
```

- `PluginEntry` 的实现类必须**无参构造**，由清单的 `dex.entryClass` 指定。
- 宿主每个插件只建**一份** `Plugin` 实例（按 `versionCode` 缓存，装新版本会丢缓存重建）。
- `pages()` 每次打开页面时调用一次；`tools()` 每次执行工具时调用一次。两者都别做重活。

---

## PluginPage

```kotlin
abstract class PluginPage {
    abstract fun id(): String
    open fun title(): String = ""
    abstract fun render(): UiNode
    open fun onAction(actionId: String, value: String?) {}
    open fun onStart() {}
    open fun onResume() {}
    open fun onPause() {}
    open fun onStop() {}
    open fun onDestroy() {}
    fun attachInvalidator(invalidate: (() -> Unit)?)   // 宿主用，插件别调
    protected fun invalidate()
}
```

| 成员 | 说明 |
|---|---|
| `id()` | 必须与清单 `pages[].id` 对上；宿主按它找页面 |
| `title()` | 顶栏标题。空串 → 用清单里的 `title` → 再没有就用插件名 |
| `render()` | 返回这一帧的界面树。**主线程**，每次都能被调，必须快 |
| `onAction()` | 用户操作的唯一回传口，见下表 |
| `invalidate()` | 告诉宿主该重画了。**任意线程都能调**，宿主切回主线程再要 `render()` |

### `onAction(actionId, value)` 的 value

| 来源 | value |
|---|---|
| `UiButtonNode`、`UiCardNode`、`UiListItemNode`、带 `actionId` 的 `UiTextNode`、`UiRichTextNode` 里带 `actionId` 的段 | `null` |
| `UiFieldNode` | 整段当前文本（每改一个字回一次） |
| `UiSwitchNode` | `"true"` 或 `"false"` |
| `UiSelectNode` | 选中项的 `key`（不是下标） |

### 生命周期

宿主在主线程依次调 `onStart()`、`onResume()`；页面关掉时 `onPause()`、`onStop()`、`onDestroy()`。

- 页面切到后台**不会**触发 `onPause`/`onStop`，只有页面被真正关掉（出返回栈、插件被停用/卸载）才走那一串。
- `attachInvalidator` 是宿主注入用的，插件不要碰。
- 插件状态存在字段里，宿主每帧都会重新调 `render()`——不要把可变状态塞进返回的树里指望它保留。

### 失败兜底

| 情况 | 宿主行为 |
|---|---|
| `render()` 抛异常 | 画一个「插件页面渲染失败」的空状态，附异常信息；App 不崩 |
| `onAction()` 抛异常 | 静默吞掉 |
| `pages()` 抛异常 / 找不到 `id` 对应的页面 | 报「插件未启用，或页面不存在」 |
| API 版本不匹配 | 报错，页面不打开 |

---

## PluginTool

```kotlin
interface PluginTool {
    fun name(): String
    fun execute(argsJson: String): String
}
```

- `name()` 用清单 `tools[].name` 的**原名**；模型侧标识由宿主生成（`plugin_<id 长度>_<id 去点>_<tool>`），插件不用管。
- `execute` 在宿主的 **IO 线程**调用，必须**同步返回**；返回值是给模型看的纯文本，超过 **16000 字符会被截断**。
- 参数是模型给的 JSON：可能为空串（空参数工具），宿主校验过 schema 才调用；插件拿到的永远是对象。
- 抛异常不会打断小岱的循环，宿主包成 `error: plugin_failed; tool: …; reason: …`。

其余（参数 schema 允许的关键字、安装时的校验规则、工具开关）见 [插件开发指南](Plugin-Guide#7-给小岱用的工具)。

---

## PluginContext

```kotlin
interface PluginContext {
    val pluginId: String
    val appVersionCode: Int
    val isDarkTheme: Boolean
    val primaryColor: Int
    val applicationContext: Context
    fun schoolTool(name: String, argsJson: String): String
    fun openAsset(name: String): ByteArray?
    fun openPackageFile(path: String): ByteArray?
    fun notify(title: String, text: String)
    fun notify(title: String, text: String, headsUp: Boolean)
    fun dataDir(): String
    fun toast(message: String)
    fun log(message: String)
}
```

| 成员 | 说明 |
|---|---|
| `pluginId` | 当前插件 id |
| `appVersionCode` | 宿主的 `BuildConfig.VERSION_CODE` |
| `isDarkTheme` | 宿主当前是否深色。**首帧之后才注入**（注入完宿主会再要一次树），别在构造时读 |
| `primaryColor` | 宿主主题主色，ARGB。插件自绘（比如自己算渐变、给 `UiTextNode.argb` 传色）时用 |
| `applicationContext` | 宿主 Application Context，做通知/工具之类非 UI 的事 |
| `schoolTool(name, argsJson)` | 只读学校取数桥，见下 |
| `openAsset(name)` | 读**插件 APK** 的 `assets/`；不存在返回 `null` |
| `openPackageFile(path)` | 读**插件包**里的文件（相对包根，如 `data.json`）；路径跳出包或读不到返回 `null` |
| `notify(title, text)` | 普通通知（状态栏 + 声音，不弹窗） |
| `notify(title, text, headsUp)` | `headsUp = true` 走另一个高重要级别渠道，会**悬浮**弹出来 |
| `dataDir()` | 插件自己的可写目录 `filesDir/plugins/data/<id>`，宿主已建好 |
| `toast(message)` | 主线程 Toast |
| `log(message)` | logcat，tag 为 `Plugin/<id>` |

### 通知的两个细节

- 渠道由宿主统一建：普通的是「插件通知」（IMPORTANCE_DEFAULT），悬浮的是「插件提醒（悬浮）」（IMPORTANCE_HIGH + 振动）。用户可以在系统设置里单独关掉后者。
- 同一个插件**共用一个通知 id**，后一条会盖掉前一条——适合「状态更新」；要同时留好几条就自己区分标题。
- 别刷屏：用户嫌烦会直接把整个 App 的通知关掉。

### `schoolTool` 白名单（19 个，只读）

```
get_calendar          get_schedule          get_exam_schedule
search_school_courses get_empty_rooms       get_attendance
get_grades            get_card_info         get_notifications
search_yellow_page    find_faculty          get_library
list_zyxf             read_zyxf_file        get_textbooks
get_coupons           get_lms               get_lms_activity
get_fitness_score
```

返回值的 JSON 形状：

```json
{
  "ok": true,
  "tool": "get_grades",
  "text": "……写给小岱看的自然语言……",
  "widgets": [ { "type": "grades", "…": "…" } ]
}
```

| 情况 | 返回 |
|---|---|
| 名字不在白名单（含所有写类工具） | `{"ok":false,"tool":"…","error":"not_allowed"}` |
| 在主线程调用 | `{"ok":false,"tool":"…","error":"main_thread"}` |
| 内部异常 | `{"ok":false,"tool":"…","error":"<异常信息，最长 200 字>"}` |
| 成功 | `{"ok":true,…,"widgets":[…]}` |

- **必须在非主线程调用**。
- `text` 是给小岱看的，**不是稳定契约**；画界面请用 `widgets`（`type` 形如 `schedule` / `grades` / `rooms` / `notices`）。个别工具不产卡片，那时 `widgets` 是空数组。
- 登录、MFA、WebVPN、缓存、限流都复用 App 自己的那一套，插件拿不到 cookie 和站点会话。

---

## 界面树：UiNode

插件**不画界面**，只描述界面。宿主用盒子自己的组件（miuix + designsystem）渲染，所以深色模式、主题色、字阶、圆角、毛玻璃、按压反馈自动跟盒子一致。

```kotlin
sealed class UiNode
```

树里只会出现下面这些类，插件一个 Compose 符号都不需要——Compose 对象永远不跨 classloader。

### 通用约定

- 文字是**纯文本**，v2 不解析 Markdown。
- 节点里不要放可变状态：宿主每帧重新要一次树，插件改完字段调 `invalidate()`。
- 宿主**没有**硬性的树深/节点数拦截（节点注释里建议「深度 ≤ 24 层、单子树 ≤ 2000 节点」，那是自律值）。真造一棵两万节点的树，卡的是你自己的页面。
- 所有 `Dp` 都是 `Int` 像素值（dp 数值本身），不是 `Dp` 类型。

### 枚举

| 枚举 | 取值 |
|---|---|
| `UiTextStyle` | `Display` / `Title` / `Section` / `Body` / `Caption` |
| `UiTextColor` | `Default` / `Secondary` / `Primary` / `Success` / `Warning` / `Error` |
| `UiAlign` | `Start` / `Center` / `End` |
| `UiButtonStyle` | `Filled` / `Tonal` / `Plain` |
| `UiBadgeTone` | `Neutral` / `Accent` / `Warning` |

**字阶实际映射**（宿主换成自己的字号表，插件别假设像素值）：

| 插件写 | 宿主用 |
|---|---|
| `Display` | title1（页面大标题） |
| `Title` | title2（分区） |
| `Section` | title3（卡片标题） |
| `Body` | body2（正文） |
| `Caption` | footnote2（脚注） |

---

### 布局容器

#### `UiColumnNode(children, spacingDp = 12, alignment = UiAlign.Start)`

竖排。`spacingDp` 是子节点间距，`alignment` 是**水平**对齐（Start / Center / End）。

#### `UiRowNode(children, spacingDp = 8, horizontal = UiAlign.Start, vertical = UiAlign.Center)`

横排。`horizontal` 决定子节点靠左 / 居中 / 靠右；`vertical` 决定高矮不一时怎么对齐（`Start` = 顶部，`End` = 底部，默认垂直居中）。

#### `UiFillWidthNode(child)`

让子节点撑满可用宽度。容器的宽度默认是「最宽子节点」那么宽，所以 `alignment = End/Center` 只是对齐到那一小块——套一层这个，`alignment` 才会相对整行 / 整张卡生效。文字也能用它撑开。

```kotlin
UiFillWidthNode(UiColumnNode(children, alignment = UiAlign.End))
```

> 放在 `UiRowNode` 里时别拿它包 `UiWeightNode`：权重只认 Row 的直接子节点，被包住就不生效。要权重就把 `UiWeightNode` 套在外面：`UiWeightNode(1f, UiFillWidthNode(child))`。

> **文字对齐跟着容器走**：容器的水平对齐会传给里面的文字，`UiTextNode` / `UiRichTextNode` 会跟着右对齐，长文本填满一行时也一样，插件不用在前面补空格凑位置。卡片、网格、横滑行、流式换行内部按左起排，进这些容器就重置成左对齐。

#### `UiWeightNode(weight, child)`

像 `Modifier.weight`，在 `UiRowNode` 里按权重分宽度（1:2 两栏之类）。**只有作为 `UiRowNode` 的直接子节点才生效**，放在别处会被忽略、当普通节点渲染。`weight ≤ 0` 按 0.01 兜底。

#### `UiGridNode(columns, children)`

网格，`columns` 会被夹到 1..4，子节点**等宽**，行内间距与行距都是 10dp；最后一行不满时补空位（不会把剩下的格子拉宽）。

#### `UiScrollRowNode(children, spacingDp = 8)`

横向滚动的一行：子节点按自身内容宽度排、放不下左右滑，整行撑满可用宽度、垂直居中。**每个子节点宽度上限 280dp**，所以别把需要撑满宽度的东西塞进来——横滑里没有「撑满」这回事。

#### `UiFlowRowNode(children, spacingDp = 8)`

流式换行：放不下就换下一行，行内左对齐，行高按该行最高的那个定。徽章、标签、按钮组用它。

---

### 内容节点

#### `UiTextNode(text, style = Body, secondary = false, maxLines = 0, color = null, argb = null, bold = false, italic = false, underline = false, strikeThrough = false, actionId = "")`

一段文字。样式可叠加（加粗 + 斜体 + 下划线 + 删除线）。

- `maxLines = 0` 不限行数；大于 0 时超出用省略号。
- 颜色优先级：`argb` > `color` > `secondary` > 默认正文色。
- **`actionId` 非空时这段文字可点**（回传 `onAction(actionId, null)`），且如果没指定 `color`/`argb`/`secondary`，自动用**主题主色**——用户才看得出能点。适合「查看全部 ›」这种。

#### `UiRichTextNode(spans, style = Body)`

混排富文本：同一行里不同样式、不同链接的文字贴在一起，读起来是一句话。用 `UiRowNode` 拼多个 `UiTextNode` 也行，但段与段之间会带间距。

```kotlin
UiRichTextNode(
    style = UiTextStyle.Body,
    spans = listOf(
        UiTextSpan("成绩已更新，"),
        UiTextSpan("点这里看", actionId = "open_grades", bold = true),
        UiTextSpan("。", color = UiTextColor.Secondary),
    ),
)
```

`UiTextSpan` 字段与 `UiTextNode` 的对应字段同义，没有 `secondary`；`actionId` 非空的那一段可点、默认主色。

#### `UiCardNode(child, actionId = "", paddingDp = 16)`

一张卡片，里面放任意节点。圆角 16dp、背景用宿主的 `surfaceVariant`，`paddingDp` 是内容内边距（默认 16，放图标网格、贴边设计时调小）。`actionId` 非空时**整张卡可点**，并且有下沉按压反馈 + 按压遮罩。

#### `UiButtonNode(label, actionId, style = Filled, enabled = true, fillWidth = false)`

| `style` | 外观 |
|---|---|
| `Filled` | 主色实心按钮 |
| `Tonal` | 次要底色按钮 |
| `Plain` | 文字按钮（看起来像链接） |

- `fillWidth = true` 撑满一行；放在 `Column` 里的主操作按钮一般都要开，否则只有文字那么宽。N 个按钮排一行用 `UiRowNode` 包起来。
- `enabled = false` 时点击不触发，`Filled` 的文字会变成次要色。

#### `UiSwitchNode(label, checked, actionId, summary = "", enabled = true)`

开关行：标题 + 可选说明 + 右侧开关，画成设置页那种 `SwitchPreference` 行。点击回传**目标值**（`"true"` / `"false"`），插件自己改 `checked` 再 `invalidate()`。

#### `UiKeyValueNode(label, value, secondary = false)`

一行「标签 —— 值」，值靠右。成绩、卡余额这类一行一条最合适。`secondary` 让值用次要色。

#### `UiProgressNode(value, label = "")`

进度条。`value` 会被夹到 0..1，数值变化有 420ms 平滑动画；`label` 非空时显示在条的上方（脚注色）。

#### `UiBadgeNode(text, tone = Neutral)`

小徽章，`footnote2` 字号、8dp 圆角。「已满」「可预约」「欠费」这类状态标签。

| `tone` | 用色 |
|---|---|
| `Neutral` | 表面色 8% 底 + 次要文字色 |
| `Accent` | 主色 16% 底 + 主色文字（`primaryColor` 跟主题走） |
| `Warning` | 警示色 18% 底 + 警示色文字 |

#### `UiListItemNode(title, subtitle = "", trailing = "", actionId = "")`

设置页那种行：标题 + 可选副标题 + 右侧文字。比 `UiCardNode` 轻，适合连续的行。标题与副标题各最多 2 行、超出省略；`actionId` 非空时整行可点。

#### `UiFieldNode(label, value, actionId, hint = "")`

单行输入框。用户**每改一个字**都会通过 `onAction(actionId, 新文本)` 回传整段文本；插件自己存下来再 `invalidate()`——值以插件为准，宿主不缓存。

> 注意：`hint` 字段目前**不会被渲染**（宿主只用了 `label` 和 `value`）。想在输入框里放提示文字，暂时写进 `label`。

#### `UiSelectNode(label, value, options, actionId, summary = "")`

下拉单选，画成设置页那种「标题 + 当前值 + 箭头」，点开是宿主的菜单。

- `UiOption(key, label)`：`key` 会原样回传，**别用下标当 key**——排序一变下标就错位了。
- `value` 按 `key` 匹配选中项；不在 `options` 里时不会报错（只是没有选中项）。
- `options` 为空时这一行禁用、显示「暂无可选项」。
- 注释里建议选项 ≤ 8 个（再多就该插件自己开一页列表），但宿主**没有硬拦**。

#### `UiIconNode(name, sizeDp = 24)`

一个图标。名字取自宿主的白名单（见下方），认不出来的画一个灰色占位图标，不会崩也不会空白。颜色跟随主题正文色，插件不要指定。

#### `UiIconButtonNode(name, actionId, enabled = true, sizeDp = 22, description = "")`

一个只有图标的圆形按钮。40dp 触控区，按下走宿主的涟漪反馈；点了从 `onAction(actionId, null)` 回来。

`name` 同样走下面那份白名单，认不出来的画灰色占位；`enabled = false` 时变灰、点不动。启用时图标用主题主色，所以它天然是「强调动作」——刷新、重试、删除这类。`description` 是读屏说明，空串就不报。

> 这是**新加的节点**，不是给 `UiIconNode` 补了个 `actionId`：给已经发出去的节点加参数会改掉 Kotlin 默认参数的合成构造器签名，市场里装好的老插件会链接失败。反过来，你要是用了它，清单里的 `minAppVersionCode` 记得提到带这个节点的宿主版本（`101`，也就是 6.2.3）。

#### `UiImageNode(url, heightDp = 160)`

网络图片。宿主用 Coil 加载，撑满宽度、按 `heightDp` 定高、`Crop` 裁切、12dp 圆角；加载失败/断网时显示占位块。

#### `UiDividerNode` / `UiSpacerNode(heightDp = 8)`

分隔线；竖向留白。

#### `UiLoadingNode(text = "正在加载…")` / `UiEmptyNode(title, subtitle = "")`

加载中（转圈 + 一行字）；空状态（标题 + 说明）。

---

## 图标白名单

传 `pages[].icon` 和 `UiIconNode.name` 的**语义名**，不是图标库的类名——宿主换图标集时插件不用改。白名单**只增不减**。

```
# 校园 / 学习
calendar  grade  book    card      bell      school    exam     task
classroom seat   canteen bus       doc       time      star     warning
check

# 通用操作
refresh   sync   search  filter    settings  info      help     add
edit      delete close   more      share     copy      link     open
download  upload

# 网络 / 账号
wifi      signal cloud   lock      key       login     logout   user

# 文件 / 媒体
file      folder save    image     camera    video     music

# 时间 / 记录
timer     history

# 交流 / 位置
mail      chat   call    group     location  map

# 数据 / 钱
money     pay    chart   trend

# 杂项
error     success bug    tool      code      lightbulb
```

解析不了的名字按默认处理：`pages[].icon` 走类型默认（dex 拼图 / web 地球），`UiIconNode` / `UiIconButtonNode` 画灰色拼图占位。

---

## 目前还别指望的东西

写文档要老实：下面这些在 v2 里没有行为，别照着写然后等它生效。

| 东西 | 现状 |
|---|---|
| `UiFieldNode.hint` | 解析、渲染都没用它 |
| `UiSelectNode` 的 8 项上限 | 注释里的建议，宿主没拦 |
| `web.capabilities`（`theme` 等） | 清单能写，宿主解析了但没有任何行为 |
| 清单里的 `icon` | 字段在校验，但插件列表当前不画图标 |
| 树的深度 / 节点数上限 | 注释里建议 24 层 / 2000 节点，没有硬拦截 |
| 插件页的 `xjtu://` 深链 | 路由 id `plugin/<id>/<pageId>` 有效，但外部 `xjtu://` 没给插件开入口 |

---

## 变更策略

- **加字段**：**会破坏已编译插件的二进制兼容**（默认参数合成构造器签名变了）。实在要加，就接受旧插件必须重编，或者改成包装节点绕开。
- **加节点**：新的 `UiNode` 子类，不升 `VERSION`。新节点的类只存在于新版本宿主里——老宿主根本没有这个类，插件用了就会加载失败，所以插件用了新节点必须自己把 `minAppVersionCode` 提到有它的那个 App 版本码。
- **改语义 / 改签名**：升 `VERSION`，老插件会被拒加载，得跟着改。
- 白名单（图标、`schoolTool`）与枚举只会新增，不会删已有的值。
