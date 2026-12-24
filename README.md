# GitHub 风格 Hugo 主题（hugo-theme-github）

把站点 [a.432600.xyz](https://a.432600.xyz)（原 Halo 主题 `halo-theme-github` 的静态化版本）的界面与功能，移植成可独立使用的 **Hugo 主题**。

配色、顶栏、侧边栏、贡献图、标签云、站点动态、角色墙、页脚顺序、404 版式都与静态站点保持一致。原来靠后端提供的接口，改成在 Hugo 构建时由模板生成静态 JSON（`/data/content.json`、`/data/search-index.json`），所以**不需要任何后端**。

> 本仓库只有主题本体，与站点仓库 / Hexo 版主题各自独立：
> - 站点（Halo 静态化版，a.432600.xyz 的源码）：[`blog`](https://github.com/xgnw/blog)
> - Hexo 版主题：[`hexo-theme-github`](https://github.com/xgnw/hexo-theme-github)


## 配套图形客户端（推荐）

不想敲命令的话，可以配一个桌面客户端写文章、改站点与主题参数、看实时预览：

- **[Hugo Publisher](https://github.com/aligoren/hugo-publish)** —— 开源（MIT）的 Hugo 桌面客户端，同样是 **Tauri + React + Rust** 的技术栈，Windows / macOS / Linux 都有构建。带 Markdown 可视化编辑、前置元数据表单、`hugo server` 实时预览和 git 发布，作者主要在 Windows 上日用。
- **[Hugo Studio](https://github.com/hugo-tools/hugo-studio)** —— 功能更全的 Tauri 2 桌面端（MIT）：内容树、菜单可视化编辑、data 文件表格化编辑、主题参数表单、内置 `hugo server` 预览和完整 git 操作，并且尽量不改动你文件里的注释与格式。Windows 有 NSIS 安装包。
- 本站另有一个自用的 Tauri 客户端 **星阁 / Xignew**（源码在 [`blog`](https://github.com/xgnw/blog) 仓库的 `desktop-tauri/`），只针对本站 `content/` 的数据结构，不通用，仅供参考。

> 主题本身不依赖任何客户端，`hugo` 命令行一样能出站。

## 环境要求

- Hugo **0.120.0** 及以上（Extended 版更稳妥，`time` / `jsonify` / `resources.FromString` 都用得到）
- 主题只用标准库模板，不依赖任何 Node 工具链

## 安装

```bash
# 方式一：直接拷目录
cp -r hugo-theme-github your-site/themes/

# 方式二：git submodule
git submodule add https://github.com/xgnw/hugo-theme-github your-site/themes/hugo-theme-github
```

站点 `hugo.toml` 里至少需要：

```toml
baseURL = "https://example.com/"
title = "我的博客"
theme = "hugo-theme-github"

[permalinks]
  posts = "/:slug.html"

[taxonomies]
  tag = "tags"
  category = "categories"

[markup.highlight]
  lineNos = false      # 主题 CSS 按 GitHub 风格处理裸 pre/code，开行号会双列错位

[markup.goldmark.renderer]
  unsafe = true        # 文章里允许内嵌 HTML
```

完整的参数清单见 `exampleSite/hugo.toml`，把它复制到站点根目录直接改最省事。

## 目录约定

Hugo 是按**目录**决定版式的，所以有三个固定 section 名：

| 路径 | 内容目录 | 版式文件 |
| --- | --- | --- |
| `/` | —（首页） | `layouts/index.html` |
| `/archives/` | `content/archives/_index.md`（`type: archives`） | `layouts/archives/list.html` |
| `/characters/` | `content/characters/_index.md`（`type: characters`） | `layouts/characters/list.html` |
| `/tags/`、`/categories/` | 自动 | `layouts/_default/terms.html` |
| `/tags/x/`、`/categories/x/` | 自动 | `layouts/_default/term.html` |
| 文章 | `content/posts/*.md` | `layouts/_default/single.html` |
| 普通页面（如关于） | `content/about.md` | `layouts/_default/single.html` 或 `layouts/_default/about-page.html` |
| 404 | — | `layouts/404.html` |

`/archives/` 与 `/characters/` 这两个 section 文件必须存在（内容可以只有 front-matter），否则对应版式不会被触发。

## 主题参数

全部写在站点 `hugo.toml` 的 `[params]` 下，与 Hexo 版一一对应：

```toml
[params.footer]
  order = ["copyright", "halo", "records", "provider", "runtime"]
  halo_text = ""
  icp_number = ""
  public_security_number = ""
  provider_name = "Cloudflare Pages"
  provider_url = "https://pages.cloudflare.com/"
  site_start_time = "2024-01-01T00:00:00+08:00"
```

- `order` 决定页脚从左到右的顺序，可选 `copyright` / `halo` / `records` / `provider` / `runtime`，删掉即不渲染。改完重启 `hugo server` 生效。
- `site_start_time` 用于页脚「已运行 x 天 x 时 x 分 x 秒」。

菜单用 Hugo 原生 `[[menu.main]]`：

```toml
[[menu.main]]
  name = "角色"
  url = "/characters/"
  weight = 50
  [menu.main.params]
    icon = "octicon:people-16"
```

- 不写 `icon` 时按路径自动匹配默认图标（与 Halo 版一致）。
- `params.icons.custom` 可精确覆盖：

```toml
[[params.icons.custom]]
  path = "/characters"
  icon = "octicon:people-16"
```

其它常用参数：`params.profile`（头像、名字、状态 emoji、资料行）、`params.sidebar`（标签云 / 分类 / 恩爱计时）、`params.header`（时钟、天气）、`params.home`（最新文章数、贡献图语言、动态条数）、`params.comments`（giscus）、`params.characters`、`params.not_found`、`params.styles`。

## 侧栏站点路牌

左侧栏「更多信息」区第一块是站点路牌（蓝色牌头 + 西 / 东 箭头循环切换），样式与「恩爱计时 / 站点标签 / 站点分类」一致。在站点配置里写 `params.sidebar.signpost`：

```toml
[params.sidebar.signpost]
  enabled = true
  [[params.sidebar.signpost.locations]]
    text = "我在武汉很想你"        # 牌头大字
    name = "爸比娃娃的自留地"      # 站点名
    sub = "主站 · 记录生活灵感"    # 副标题，留空不显示
    url = "https://888333.xyz/"    # 留空则整条不可点
    avatar = ""                    # 小头像，留空不显示
```

列表第一项默认显示，点「东」按列表顺序往后切。

## 侧栏社交图标

头像名字下方是一排 28×28 的社交图标（`.profile-social`），悬停显示名称、变主题蓝并带浅灰底。配置：

```toml
[params.profile]
  social = [
    { icon = "octicon:mark-github-16", label = "GitHub", url = "https://github.com/xgnw" },
    { icon = "octicon:mail-16", label = "邮箱", url = "mailto:you@example.com" },
    { icon = "octicon:rss-16", label = "RSS", url = "/index.xml" },
  ]
```

`icon` 必须是离线图标包内已有的名字，`http(s)` 链接会新窗口打开。原来是 `params.profile.meta` 文字行，现已由社交图标行取代。
## 静态数据接口（关键）

`layouts/partials/publish-data.html` 在首页渲染时把数据组织成与原站点一致的 Halo 结构，再用 `resources.FromString` + `.Publish` 写到：

| 文件 | 内容 |
| --- | --- |
| `/data/content.json` | `site`、`posts`、`tags`、`categories`、`moments`、`photos`、`singlePages` |
| `/data/search-index.json` | 搜索索引：`title` / `permalink` / `description` / `content` / `categories` / `tags` |

贡献图、标签云、分类列表、站点动态、站内搜索都读这两个文件，所以**不需要改站点的 `outputs` 配置**。

「瞬间」「图库」可选，在站点 `data/` 目录下加数据文件即可：

```yaml
# data/moments.yaml
- date: 2026-12-18T09:00:00+08:00
  content: 看人之短，天下无一可交之人。
  upvote: 0

# data/photos.yaml
- name: 相册一
  slug: album-1
  date: 2026-12-01T00:00:00+08:00
  photos:
    - url: /images/a.jpg
      name: 第一张
      description: 说明
```

## 评论

默认关闭。`params.comments.enabled = true` 且 `provider = "giscus"` 时，文章底部会挂 giscus：

```toml
[params.comments]
  enabled = true
  provider = "giscus"
  repo = "用户名/仓库"
  repo_id = "R_xxx"
  category = "Announcements"
  category_id = "DIC_xxx"
  mapping = "pathname"
  lang = "zh-CN"
```

Hugo 是纯静态，原站点的 `/api/comments`、`/api/visit` 这类 Cloudflare Functions 接口不存在，因此评论只能用 giscus，浏览量为 0 占位。

## 本地预览 / 构建

```bash
# 主题自带的示例站点
cd exampleSite
hugo server --themesDir ../.. -t hugo-theme-github --bind 127.0.0.1 -p 1313

# 构建
hugo --themesDir ../.. -t hugo-theme-github
```

在真实站点里（主题放在 `themes/` 下）直接 `hugo server` 即可。

`exampleSite` 里已经准备好两篇示例文章、`archives` / `characters` 的 section 文件、关于页，以及一份角色墙示例数据。

## 部署

产物是纯静态文件，`public/` 目录直接扔给 Cloudflare Pages / Netlify / Vercel / Nginx 都行。若用 Cloudflare Pages：

- 构建命令：`hugo --minify`
- 输出目录：`public`

## 与 Halo 版的差异

| 项目 | Halo 静态站 | 本 Hugo 主题 |
| --- | --- | --- |
| 数据来源 | 构建期从 Halo API 拉取写成 JSON | 模板渲染时用 `resources.FromString` 生成 JSON |
| 评论 | Cloudflare Functions `/api/comments` | giscus |
| 浏览量 | Cloudflare Functions `/api/visit` | 占位 0 |
| 文章摘要 | 构建脚本截取 120 字 | `.Summary` 去标签后截 120 字，规则一致 |
| 页脚顺序 | `site.yaml` 的 `footer.order` | `params.footer.order` |
| 代码高亮 | 构建期 marked + 自定义样式 | Goldmark 高亮 + `noClasses = false`，样式与主题 CSS 对齐 |

## 目录结构

```
hugo-theme-github/
├── theme.toml
├── layouts/
│   ├── baseof.html
│   ├── index.html              首页（含数据接口生成）
│   ├── 404.html
│   ├── archives/list.html      归档
│   ├── characters/list.html    角色墙
│   ├── _default/{single,list,term,terms,about-page}.html
│   └── partials/
│       ├── head.html / header.html / sidebar.html / footer.html
│       ├── menu-icon.html / post-card.html / pagination.html / comments.html
│       └── publish-data.html   生成 /data/*.json
├── static/
│   ├── assets/                 前端 JS/CSS（与原站一致）
│   ├── characters/             角色墙脚本 + data.json 占位
│   └── avatar.svg
└── exampleSite/
```

## 常见问题

**`/archives/` 打开是普通列表**：缺 `content/archives/_index.md`，或里面没写 `type: archives`。

**首页贡献图一直转圈**：`public/data/content.json` 没生成。确认主题是 0.120+，且首页（`layouts/index.html`）里有 `{{ partial "publish-data.html" . }}`。

**代码块出现行号列 / 两列错位**：`[markup.highlight] lineNos = false`。

**改了页脚顺序没生效**：`hugo server` 需要重启；`params.footer.order` 是数组，注意 TOML 的 `[...]` 语法。

**图标是离线包**：`local-icons.js` 里内置了一份固定图标集（octicon / solar / lucide / mingcute / lineicons / ri / tabler / material-symbols 等共 14 个集合）。菜单、侧栏、页脚能引用的图标必须在这份集合里，写一个不存在的名字会显示成空白（例如 `octicon:file-directory-16` 原先就不在包里，已补上）。要用新图标，把它的 body path 追加进 `local-icons.js` 里 `DATA.<集合>.icons` 即可，不需要联网。
