# 插件开发指南

> 这份文档面向**想给岱宗盒子写插件的人**。每个节点、每个方法的确切字段与渲染行为在 [插件 API 文档](Plugin-API) 里，这里讲怎么把插件做出来、打包、装进去、上架。
>
> 内容按 `xjtu-dzhz/dzhz` 的 `dev` 分支核对（2026-11-28）。和代码对不上时以代码为准，也欢迎在 Discussion 里指出来。

---

## 1. 插件是什么

插件是**一个 zip 包**，里面放清单和（可选的）代码或网页：

| 类型 | 包里放什么 | 运行方式 |
|---|---|---|
| `dex` | 一个小 APK | 宿主用独立的 `DexClassLoader` 把入口类加载进 App 进程，插件只交出**界面描述**，宿主用盒子自己的组件渲染 |
| `web` | 什么都不用放（或放几个资源文件） | 用盒子内置浏览器打开声明的那个网址 |
| `declarative` | —— | 暂时不支持，解析到直接报错 |

几个从设计上就定死的点：

- **插件不画界面**。dex 插件不依赖 Compose、不带 lifecycle、不带协程，只返回 `UiNode` 树；深色模式、主题色（含莫奈取色）、字阶、圆角、毛玻璃、按压反馈全都自动跟盒子一致。
- **同进程、同 uid**。dex 插件加载进来以后权限**等同 App**，能读私有目录、登录会话和本机数据。`PluginContext` 那套接口是「方便」，不是「隔离」——安全模型见第 11 节。
- **包格式固定**：`dzhz.plugin.json` + `dzhz.plugin.sig` + 你的文件，由 `package.py` 生成并签名。

---

## 2. 五分钟上手

两个模板仓库都是 GitHub 模板仓库，右上角 **Use this template** 复制一份就能开始改：

- dex 插件：<https://github.com/xjtu-dzhz/dzhz-plugin-template>（模板里有一页把所有组件都摆了一遍）
- web 插件：<https://github.com/xjtu-dzhz/dzhz-plugin-web-template>

两个都是 GPL-3.0，和盒子本体一致。

### dex 插件三步

1. **改身份**：`plugin.manifest.json` 里的 `id`（小写字母开头，2–32 位，可含 `.` `_`）、`name`（1–14 字）、`author`；`plugin/build.gradle.kts` 的 `namespace` / `applicationId`；`AndroidManifest.xml` 的 `android:label`。包名改了就同步改源码目录和 `dex.entryClass`。
2. **写页面**：`TemplatePage.render()` 返回一棵 `UiNode` 树。状态放字段里，改完调 `invalidate()`；用户操作从 `onAction(actionId, value)` 回来。
3. **构建打包**：

```bash
./gradlew :plugin:assembleDebug
python3 package.py plugin/build/outputs/apk/debug/plugin-debug.apk
```

产物是 `<id>-<version>.zip`，装进盒子：**插件 → 右上角设置 → 从文件安装**，选这个 zip。

### web 插件三步

1. 改身份（同上）；
2. 配 `web` 段（`startUrl` / `origins` / `vpn`）；
3. `python3 package.py` 出 zip，同样从文件安装。

### 自动构建

两个仓库都带 `.github/workflows/build.yml`：push 会把产物构建到 **Artifacts**；手动 `Run workflow`（填版本号）才传到 **Release**。

### `plugin-api/` 是副本，别改

`plugin-api/src/main/java/com/xjtu/toolbox/plugin/api/` 下的 `PluginApi.kt`、`PluginUi.kt` 是宿主 `plugin/api` 的副本，已经 `.gitignore` 掉：

- 平时不用管，`assembleDebug` 前会自动补上缺的文件；
- 想立刻刷新：`./sync-api.sh` 或 `./gradlew :plugin-api:syncPluginApi -PsyncApi`；
- **不要在这两个文件里改东西**——宿主加了节点或字段，去改盒子仓库的 `plugin/api/`，这边重新拉就同步了。

---

## 3. 包格式

```
plugin.zip
├── dzhz.plugin.json     清单
├── dzhz.plugin.sig      对清单「原始字节」的 SHA256withECDSA 签名（Base64）
├── plugin.apk           dex 插件的代码（路径由 dex.apk 指定）
└── ...                  files[] 里声明过的其他文件
```

- 签名签的是**清单的原始字节**，不是整个 zip；包里其他文件靠清单里的 `files[]` 逐条 sha256 + 大小核对。
- `files[]` 里**不许**声明 `dzhz.plugin.json` 和 `dzhz.plugin.sig` 自己。
- 包里的条目上限 64 个，解压后总量上限 32 MB。
- 包内路径不许绝对路径、不许 `..`、不许反斜杠、不许空段。

### 清单示例（dex）

```json
{
  "manifestVersion": 1,
  "id": "top.dzhz.plugin.sample",
  "name": "示例插件",
  "summary": "一句话简介，列表里最多三行",
  "version": "1.0.0",
  "versionCode": 12,
  "minAppVersionCode": 101,
  "author": { "name": "Hz6826", "url": "https://github.com/Hz6826" },
  "authorAvatar": "",
  "projectUrl": "",
  "icon": "",
  "type": "dex",
  "apiVersion": 2,
  "dex": {
    "apk": "plugin.apk",
    "entryClass": "top.dzhz.plugin.sample.TemplatePlugin",
    "pages": [
      { "id": "home", "title": "组件一览", "group": "基础", "icon": "calendar", "iconColor": "#315FD4" },
      { "id": "about", "title": "关于", "shortcut": false }
    ],
    "tools": [
      { "name": "echo", "definition": { "type": "function", "function": { "name": "echo", "description": "原样返回" } } }
    ]
  },
  "files": [
    { "path": "plugin.apk", "sha256": "<64 位小写十六进制>", "size": 2538474 }
  ],
  "pubkey": "<ECDSA P-256 公钥，SPKI DER 的 Base64>"
}
```

### 清单示例（web）

```json
{
  "manifestVersion": 1,
  "id": "top.dzhz.plugin.webdemo",
  "name": "网页插件",
  "summary": "用盒子内置浏览器打开一个网页",
  "version": "1.0.0",
  "versionCode": 1,
  "minAppVersionCode": 101,
  "author": { "name": "你的名字", "url": "https://github.com/your-name" },
  "type": "web",
  "web": {
    "startUrl": "https://ehall.xjtu.edu.cn/",
    "origins": ["https://ehall.xjtu.edu.cn"],
    "allowSubdomains": true,
    "capabilities": ["theme"],
    "vpn": "optional_on"
  },
  "files": [],
  "pubkey": "<同上>"
}
```

web 插件可以一个文件都不带（`files` 为空数组照样合法），但 `pubkey` 和签名一样不能少。

---

## 4. 清单字段

### 顶层

| 字段 | 必填 | 规则 |
|---|---|---|
| `manifestVersion` | 是 | 清单格式版本，目前只认 `1` |
| `id` | 是 | `^[a-z][a-z0-9_.]{1,31}$`：小写字母开头，2–32 位，可含 `.` `_`。装过之后这就是插件的身份 |
| `name` | 是 | 1–14 个字（详情页顶栏放得下） |
| `summary` | 否 | 一句话简介；插件列表里最多显示 3 行，详情页不限 |
| `version` | 否 | 给人看的版本名，如 `1.0.0` |
| `versionCode` | 是 | 正整数；**每次更新必须比已装的大** |
| `minAppVersionCode` | 否 | 需要的最低 App 版本码；默认 0。插件用了新组件就要跟着提 |
| `author` | 否 | `{ "name": "…", "url": "…" }` |
| `authorAvatar` | 否 | 包内图片路径（可选）；没填就用作者名首字画个圆形占位 |
| `projectUrl` | 否 | 插件页侧栏底部「项目地址」链接的目标 |
| `icon` | 否 | 包内图片路径。**注意：插件列表当前不画图标**，这个字段只是为了格式完整 |
| `type` | 否 | `dex` / `web` / `declarative`，默认 `dex` |
| `apiVersion` | dex 必填 | 必须**完全等于**宿主的 `PluginApi.VERSION`（现在是 `2`） |
| `dex` | dex 必填 | 见下 |
| `web` | web 必填 | 见下 |
| `files` | dex 必填 | 包里**所有**可被宿主读取的文件，逐条带 `sha256`（64 位小写十六进制）与 `size` |
| `pubkey` | 是 | 签名公钥，ECDSA P-256，SPKI DER 的 Base64。第一包装进来时它的 sha256 会被记下来（TOFU） |

### `dex` 段

| 字段 | 规则 |
|---|---|
| `apk` | APK 在包内的路径，必须在 `files[]` 里声明过 |
| `entryClass` | 实现 `PluginEntry` 的类，必须有无参构造 |
| `pages` | 页面清单，**最多 8 个**；`id` 匹配 `^[A-Za-z0-9_-]{1,32}$`，不许重复 |
| `tools` | 小岱工具清单，**最多 16 个**；`name` 匹配 `^[A-Za-z0-9_-]{1,20}$`，不许重复 |

`pages` 与 `tools` 至少要有一个。

### `pages[]` 的每一项

| 字段 | 默认 | 说明 |
|---|---|---|
| `id` | — | 和 `PluginPage.id()` 对上号 |
| `title` | 插件名 | 顶栏标题 |
| `group` | `""` | 侧栏目录的一级分组名；空串 = 顶级条目，不挂任何分组 |
| `icon` | 按类型 | 图标语义名（见 [API 文档](Plugin-API#图标白名单)）。dex 默认拼图、web 默认地球 |
| `iconColor` | 按类型 | `#RRGGBB`。dex 默认橙 `#F97316`、web 默认蓝 `#3B82F6`，和列表里的类型徽章同色 |
| `shortcut` | `true` | 允不允许放到首页当快捷方式 |

### `web` 段

| 字段 | 说明 |
|---|---|
| `startUrl` | 必须 https |
| `origins` | 允许停留的站点，只写 scheme + host，如 `https://ehall.xjtu.edu.cn` |
| `allowSubdomains` | 是否连子域名一起放行 |
| `capabilities` | 声明宿主能给网页的能力。**目前这个字段解析了但还没有实际行为**，写了也不会出错；网页的深浅色由内置浏览器自己跟 |
| `vpn` | `required` / `optional_on` / `optional_off` / `off`，见第 9 节 |

`authorAvatar`、`icon` 如果填了路径，就必须在 `files[]` 里声明，且路径安全。

---

## 5. 安装时会校验什么

装包（从文件安装、市场下载都走同一条路）按这个顺序过一遍，任何一条不过就整包拒装：

1. 包大小合理（非空，且不超过 32 MB + 8 MB 余量）；
2. zip 条目不为空、≤ 64 条、每条路径安全；
3. 根目录必须有 `dzhz.plugin.json` 和 `dzhz.plugin.sig`；
4. 解析清单 + 过完第 4 节的所有规则；
5. **验签**：`SHA256withECDSA` 校验清单原始字节，同时算出签名者指纹；
6. **逐条核对 `files[]`**：存在、不是目录、大小对、sha256 对，累计不超过 32 MB；
7. `minAppVersionCode` 不能大于当前 App 的 versionCode；
8. 如果是更新：签名者指纹必须和已装版本一致，`versionCode` 必须更大；
9. dex 插件额外：把包里的 APK 解到临时目录、反射看入口类是否实现 `PluginEntry`，且 APK 里 `classes*.dex` 数量在 1–8。

装完还会**再问一次**（确认对话框），确认后才解压落盘：解压时再核一次 sha256 和大小（防「校验完再替换」），先写 `.staging` 目录再改名，旧版本目录删掉，最后把文件设成只读（Android 14+ 要求 dex 所在文件不可写）。

落盘位置：`filesDir/plugins/<id>/<versionCode>/`；每个插件自己的可写目录是 `filesDir/plugins/data/<id>/`（`ctx.dataDir()`，宿主会建好）。

### 信任模型：TOFU

- 第一次安装时记住**公钥 SPKI 的 sha256**；
- 之后同一个 `id` 的更新必须用**同一把私钥**签，且 `versionCode` 更大；
- 换钥匙只能让用户先卸载再装。

模板里的 `signing/plugin-ec.pem` 就是你作为发布者的身份，**别丢、别提交**。换机器就把钥匙拷过去；CI 里放仓库 Secret `PLUGIN_SIGNING_KEY`。

---

## 6. dex 插件怎么写

插件实现三个接口（`com.xjtu.toolbox.plugin.api`）：`PluginEntry`、`Plugin`、`PluginPage`，需要给小岱工具时再加 `PluginTool`。

```kotlin
class TemplatePlugin : PluginEntry {
    override fun create(context: PluginContext): Plugin = object : Plugin {
        override fun pages(): List<PluginPage> = listOf(TemplatePage(context))
        override fun tools(): List<PluginTool> = listOf(TemplateTool(context))
    }
}

class TemplatePage(private val ctx: PluginContext) : PluginPage() {
    private var loaded = false

    override fun id() = "home"
    override fun render(): UiNode = UiColumnNode(
        children = listOf(
            UiTextNode(if (loaded) "好了" else "还没好", style = UiTextStyle.Title),
            UiButtonNode("跑一下", actionId = "run", fillWidth = true),
        ),
    )

    override fun onAction(actionId: String, value: String?) {
        if (actionId == "run") {
            Thread {
                // 耗时活放后台线程；schoolTool 也必须在非主线程调
                loaded = true
                invalidate()          // 任意线程都能调，宿主会切回主线程重画
            }.start()
        }
    }
}
```

### 生命周期与线程

| 时机 | 调用 |
|---|---|
| 打开页面 | `onStart()` → `onResume()`（都在主线程） |
| 用户操作 | `onAction(actionId, value)`（主线程） |
| 每帧要界面 | `render()`（主线程，**每次都能被调**） |
| 关闭页面 | `onPause()` → `onStop()` → `onDestroy()` |

- `render()` 必须快：**数据提前取好放字段里**，别在里面做网络请求、读大文件。它每帧都可能被调一次（宿主整棵树重新组装），并不只有「状态变了」才调。
- 改完状态就调 `invalidate()`，否则用户看不到变化。
- `render()` 抛异常不会崩 App，宿主会画一个「插件页面渲染失败」的空状态；`onAction()` 抛异常也会被吞掉。**但别依赖这个**——错误被静默了，你自己也看不见。
- 插件实例每个插件只有一份（按 `versionCode` 缓存）；`pages()` 每次打开页面时调，`tools()` 每次执行工具时调。

### `onAction` 的 value 对照

| 节点 | `value` |
|---|---|
| `UiButtonNode` / `UiCardNode` / `UiTextNode`（带 `actionId`）/ `UiListItemNode` / `UiRichTextNode` 里的可点段 | `null` |
| `UiFieldNode` | 整段当前文本（每改一个字都会回传） |
| `UiSwitchNode` | `"true"` / `"false"` |
| `UiSelectNode` | 选中项的 `key` |

### 页面、侧栏目录、首页

- 一个插件最多 8 个页面，每个页面是清单 `pages[]` 的一项 + 一个 `PluginPage` 实例。
- 顶栏标题：`PluginPage.title()` 非空就用它，否则用清单里的 `title`，都没有就用插件名。
- 侧栏目录：右上角菜单按钮 → 从右侧滑进占屏幕 72% 的面板（标题「目录」）。`group` 相同的一级分组聚在一起、可折叠；没有 `group` 的统一排在所有分组**之后**。点一条切换页面（不动路由、目录自动收起），侧栏开着时返回键先收侧栏。
- 只有 1 个页面的插件不显示目录按钮。
- 侧栏底部三行靠右：`v<version> · <id>`、`作者：<name>`、`项目地址` / `插件设置` 两个链接文字（项目地址为空就不显示）。

### 首页快捷入口

每个页面默认都能上首页（`shortcut: true`）。能上首页的页面会进盒子的服务目录：

- 首页最后一组「插件」，卡片上**大字是页面标题、小字是插件名**；
- 首页编辑态的「添加卡片」面板——**一个插件一段**，段名是插件名；
- 全局搜索、经典版首页的服务列表（那里插件页单独起一段「插件」）。

两种加法：插件页右上角菜单左边有个**加号**（加了变**对号**，再点可移除），或者首页编辑态里自己加。只是去掉首页那一格，插件本身和数据都不动。

第一次遇到能上首页的插件页时，宿主会给改过布局的人自动补一组「插件」（补过记一个标记，删掉或搬空都不会再长回来）；之后装插件就得自己加。底栏候选暂不含插件页。

「关于」「设置」这类页建议把 `shortcut` 设成 `false`。

### 页面路由

页面路由 id 形如 `plugin/<id>`（第一页）和 `plugin/<id>/<pageId>`，插件页是**正常进返回栈的页面**（不是覆盖层），首页卡片、全局搜索、快捷方式都用这个 id。对外部 App 的 `xjtu://` 深链，目前没有给插件开入口。

---

## 7. 给小岱用的工具

工具在清单里声明**定义**，在代码里实现**执行体**：

```json
{ "name": "echo",
  "definition": { "type": "function",
    "function": { "name": "echo", "description": "原样返回",
      "parameters": { "type": "object", "additionalProperties": false,
        "properties": { "text": { "type": "string", "description": "任意文本" } },
        "required": ["text"] } } } }
```

规则：

- `definition.type` 必须是 `function`，`definition.function.name` 必须和工具名一致；
- `PluginTool.name()` 用清单里的**原名**，宿主会为模型生成唯一标识（`plugin_<id 长度>_<id>_<tool>`），同一个模型会话里不会撞车；
- `parameters` 可省略（空参数工具）；写了就必须是 `type: object` 的 schema；
- 支持的关键字：`type`、`properties`、`required`、`additionalProperties`（布尔或子 schema）、`items`（单一子 schema）、`enum`、`const`，外加 `title`、`description`、`default`、`examples`、`$comment`；**其他关键字安装时直接拒**；
- 调用时先校验参数（空参数按空对象、其他必须是 JSON 对象），过了才调 `PluginTool.execute(argsJson)`；
- `execute` 在宿主 IO 线程执行，必须**同步返回**；返回值是给模型看的纯文本，超过 16000 字符会被截断；
- 插件抛异常不会打断小岱的循环，宿主会包成 `error: plugin_failed; …`。

工具可以单独控制：插件详情页的「允许小岱调用」是二级页，上面一个总开关，下面每个工具一行（长按看 `definition`）。总开关关掉时单项设置留着，重新打开照旧生效。装、卸、更新、改开关之后，小岱在下一轮请求时读到新的目录。

web 插件**不能**提供小岱工具（它不跑代码）。要独立部署、跨客户端调用的工具，走小岱的 MCP 设置。

---

## 8. 后端能力

`PluginContext` 能给的东西不多，但够用：只读学校取数（19 个白名单工具）、读包内文件、读 APK assets、发通知、Toast、打日志、插件自己的可写目录、当前主题与 App 版本。逐个字段与返回值见 [插件 API 文档](Plugin-API#plugincontext)。

要点：

- `schoolTool(name, argsJson)` 复用 App 已有的登录、MFA、WebVPN、缓存与限流，只放行只读工具，返回 `{"ok":true,"tool":"…","text":"…","widgets":[…]}`；
- 必须在**非主线程**调用，主线程调用返回 `main_thread`；
- 写类工具（加日程、设闹钟、改设置、存文件）不在白名单里，硬调返回 `not_allowed`；
- `widgets` 是结构化卡片（课表、成绩、空教室、公告……），**画界面用这个**，别去解析 `text`（那是写给小岱看的自然语言）。

---

## 9. web 插件的 WebVPN 四档

| 值 | 含义 |
|---|---|
| `required` | 必须走 VPN，用户不能关（详情页那行灰掉） |
| `optional_on` | 可选，默认开 |
| `optional_off` | 可选，默认关 |
| `off` | 必须直连，用户不能开 |

- 只有「可选」的两档用户能在详情页改，用户的改动存在插件记录里；
- 走 VPN 时先探一次登录态（失效会在 App 内重登），再把地址改写成网关地址；
- 这时页面全在 `webvpn.xjtu.edu.cn` 下，原始域名被加密在路径里，`origins` 只能按网关放行——**想严格限制站点就别开 VPN**。

`origins` 只查**主框架导航**：跳到别的主机会被拦下并提示，子资源（图片、脚本、iframe 内容）不受限。白名单为空 = 不限制。web 插件打开的就是盒子自己的内置浏览器，缓存、Cookie、夜间模式、下载和其它网页一致。

---

## 10. 版本适配

三道校验，各管各的：

| 校验 | 字段 | 能不能加东西 |
|---|---|---|
| 清单格式 | `manifestVersion` | 现在是 1；改语义才升，App 只认 1 |
| 插件 API | `apiVersion` | dex 插件必须**等于** `PluginApi.VERSION`（2）。**v2 已冻结**：加字段、加节点类型都不升这个数 |
| App 版本 | `minAppVersionCode` | 插件用了新版才有的节点/字段，就把它提到那个版本码 |

所以「UI 树只增不改」是给宿主的约定，给插件的义务是：**用了新东西，就把 `minAppVersionCode` 提上去**。老 App 会直接拒装并提示更新，不会装进去再崩。

反过来，插件自己发更新时：`versionCode` 必须递增，签名钥匙不变。

---

## 11. 上架市场

盒子的「在线市场」读一份 JSON 索引（默认 `https://dzhz.top/plugin-market.json`，源文件在 `xjtu-dzhz/dzhz-server` 的 `services/web/public/plugin-market.json`；插件设置里可以换地址）。

```json
{
  "schema": 1,
  "updatedAt": "2026-11-26T21:30:00+08:00",
  "tags": ["示例", "模板"],
  "plugins": [
    {
      "id": "top.dzhz.plugin.template",
      "name": "插件模板",
      "summary": "一句话简介",
      "type": "dex",
      "version": "1.0.1",
      "versionCode": 13,
      "minAppVersionCode": 101,
      "author": "Hz6826",
      "authorUrl": "https://github.com/Hz6826",
      "projectUrl": "https://github.com/xjtu-dzhz/dzhz-plugin-template",
      "download": "https://github.com/xjtu-dzhz/dzhz-plugin-template/releases/download/v1.0.1/plugin.zip",
      "mirrors": [],
      "sha256": "<整包 zip 的 64 位小写十六进制>",
      "size": 792344,
      "featured": true,
      "tags": ["示例"],
      "iconName": ""
    }
  ]
}
```

- `id`、`name`、`type`（只认 `dex` / `web`）、`download`（必须 https）是必填，缺一条这条就整个跳过；
- `sha256` 是**整包 zip** 的摘要（可以带 `sha256:` 前缀，就是 GitHub Release 资产 digest）；没有它就不让装；
- `mirrors` 是同一个包的备用地址，主地址失败按顺序试；
- `featured: true` 的进市场顶部横滑「精选」；
- 根上的 `tags` 是市场筛选的选项，不写就从各条目的 `tags` 汇总；
- `schema` 比 App 认识的新就整份拒绝并提示更新 App。

安装流程：确认下载 → 下到缓存 → 核对整包 sha256 → 走和第 5 节完全一样的验签 / `files[]` / TOFU → 再确认一次 → 落盘。**索引只决定「去哪下、下的是不是这个包」，信任仍然只看包内签名。**

上架/更新：发完 Release，改索引里那一条的 `version`、`versionCode`、`download`、`sha256`、`size`，推到 dzhz-server 的 main 就会自动部署。

---

## 12. 调试与排错

- **日志**：`ctx.log(msg)` 打到 logcat，tag 是 `Plugin/<id>`；`ctx.toast(msg)` 直接弹字。
- **debug 包的快捷入口**（只在 debug 构建里生效，不用点设置页）：

```bash
adb shell am start -n com.xjtu.toolbox.debug/com.xjtu.toolbox.MainActivity \
  --es extra_plugin_install /sdcard/Download/plugin.zip

adb shell am start -n com.xjtu.toolbox.debug/com.xjtu.toolbox.MainActivity \
  --es extra_plugin top.dzhz.plugin.template --es extra_plugin_page text
```

- 插件页在主线程 `render()`，别在里面做网络请求或读大文件；断网时 `UiImageNode` 显示占位块，是正常的。

### 常见报错

| 报错 | 原因 |
|---|---|
| 签名校验失败：清单被改过，或者不是这把公钥签的 | 清单被改过；或打包用的钥匙不是第一包那把 |
| `<文件> 的 sha256 不符，包内容被改过` | 打完包又改了文件；或 `files[]` 算错了 |
| `<文件> 大小不符（清单写 N，实际 M）` | 同上 |
| 插件 API 版本 X 与宿主支持的版本 2 不兼容 | `apiVersion` 没写或不是 2 |
| 这个插件要求 App 版本 N+，当前 M | `minAppVersionCode` 提太高了 |
| 更新必须使用与已安装版本相同的签名密钥 | 换钥匙了，只能先卸载 |
| 新版本 versionCode 必须大于已装的 N | `versionCode` 忘了加 |
| 找不到入口类 / 入口类没有实现 PluginEntry | `dex.entryClass` 写错，或类没有无参构造 |
| dex 文件数 N 超出 1–8 | 依赖太多、multiDex 撑爆了，拆小一点 |
| 插件包条目过多（上限 64） / 解压后超过 32 MB | 包太肥 |
| `not_allowed` / `main_thread` | `schoolTool` 调了写类工具，或在主线程调的 |

---

## 13. 安全模型

- **dex 插件 = App 的一部分**：同进程、同 uid，权限等同 App，能读私有目录、登录会话、本机数据。`PluginContext` 只是「方便」，不是沙箱；`dump` 类工具也跑不出这个前提。
- 所以：**只装信任来源的插件**。市场里的插件都经过审核校验，但第三方插件的安全性仍然不受保障——列表里 dex 类型有红字提醒，这不是摆设。
- **web 插件不跑代码**，只加载网页，风险小得多；但它仍带着登录态访问校内站点。
- 宿主侧只做了「基本防御」：包条目数、解压总量、路径穿越、逐文件 sha256、落盘后只读。没有做额外的沙箱与内存隔离。

---

## 14. 参考

- [插件 API 文档](Plugin-API)：`PluginApi.kt` / `PluginUi.kt` 逐条说明
- 宿主的插件文档：[`docs/plugins.md`](https://github.com/xjtu-dzhz/dzhz/blob/dev/docs/plugins.md)
- 模板仓库：[dex](https://github.com/xjtu-dzhz/dzhz-plugin-template) · [web](https://github.com/xjtu-dzhz/dzhz-plugin-web-template)
- 有问题在 Discussion 里问；发现文档过时也欢迎指出
