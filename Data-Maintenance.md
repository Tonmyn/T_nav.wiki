# 数据维护（data/nav.json）

所有链接数据只有**一个文件**：仓库根目录的 `data/nav.json`。改它 = 改网页。

![一次修改是怎么上线的](images/diagram-data-flow.svg)

随机一言的语料单独放在 `public/quotes.txt`。

## 后台长什么样

链接管理按分组过滤，表格只显示文字信息，图标与颜色在编辑弹窗里设置。

![链接管理](images/admin-links.png)

![编辑链接](images/admin-link-edit.png)

## 三种改法

| 方式 | 适合 | 怎么做 |
| --- | --- | --- |
| **网页后台**（日常推荐） | 加链接、调顺序、换图标、改设置 | 打开 `/admin` 登录 → 改 → 保存（自动提交到仓库，约 1 分钟后生效） |
| **手动改文件** | 批量替换、批量导入 | 打开 `data/nav.json` → 改 → 提交 |
| **两者混用** | — | 可以，但别同时改（后提交的覆盖前一次） |

> 后台保存走的是「GitHub API 提交 → 触发构建」，所以**不是即时**；改完等一次部署（约 1 分钟）。

## 文件长什么样

```json
{
  "title": "Tonmyn 的导航页",
  "description": "首页副标题",
  "footer": "Copyright ©2026 Tonmyn",
  "search": "bing",
  "target": "_self",
  "theme": { "skin": "default", "palette": "glass", "mode": "auto", "background": "bing" },
  "engines": [
    { "id": "bing", "name": "Bing 必应", "url": "https://www.bing.com/search?q=%s", "icon": "https://favicon.im/bing.com" }
  ],
  "menu": [
    { "name": "管理", "url": "/admin" },
    { "name": "Github", "url": "https://github.com/Tonmyn/T_nav" },
    { "name": "关于本站", "url": "/about" }
  ],
  "categories": [
    {
      "name": "常用导航",
      "emoji": "🔥",
      "sites": [
        { "name": "哔哩哔哩", "url": "https://www.bilibili.com/", "icon": "https://favicon.im/www.bilibili.com?larger=true" }
      ]
    }
  ]
}
```

**数组顺序 = 页面顺序**，没有 `order` 字段，调顺序就是移动数组元素（后台用置顶/上移/下移/置底按钮）。

## 字段速查

### 顶层

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `title` | ✅ | 站点标题（浏览器标签页标题） |
| `description` | | 副标题；随机一言关闭时显示 |
| `footer` | | 页脚文字，支持少量 HTML（`<br>` 换行、`<a href>` 链接） |
| `search` | | 默认搜索引擎的 `id` |
| `target` | | 链接跳转方式：`_self` 本页（默认）/ `_blank` 新窗口 |
| `theme` | | 皮肤、配色、明暗、背景，见 [皮肤、配色与背景](Themes-and-Background) |
| `logo` | | 标签页图标，如 `logo.png`，留空用默认 |
| `beian` | | 备案号，显示在页脚并链接至备案查询 |
| `seoDescription` | | 搜索引擎描述，留空回退 `description` |
| `seoKeywords` | | 搜索引擎关键词，英文逗号分隔 |
| `about` | | 关于页内容，一行一段 |
| `heroTitle` | | 首页大标题 |
| `suggest` | | 是否开启搜索联想，`true` 开启，缺省关闭 |
| `engines` | | 搜索引擎列表 |
| `menu` | | 顶部菜单按钮 |
| `categories` | ✅ | 分类数组 |

### `categories[]`

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `name` | ✅ | 分类名 |
| `emoji` | | 分类标题前的表情，如 `🔥` |
| `icon` | | 分类图标图片地址（与 `emoji` 二选一） |
| `color` | | 分类标题颜色，留空用默认 |
| `enabled` | | 设为 `false` 时不显示，默认显示 |
| `sites` | ✅ | 链接数组 |

### `sites[]`

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `name` | ✅ | 显示名 |
| `url` | ✅ | 必须带 `https://` |
| `icon` | | 本地路径（`sitelogo/x.png`）或网络地址；留空显示默认图标 |
| `color` | | 名称颜色，留空用皮肤默认色 |
| `enabled` | | 设为 `false` 时前台隐藏，后台仍可见 |
| `note` | | 备注，暂不展示 |

### `engines[]`

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `id` | ✅ | 唯一标识，`search` 字段引用它 |
| `name` | ✅ | 按钮文字 |
| `url` | ✅ | 搜索地址，用 `%s` 代表搜索词 |
| `icon` | ✅ | 搜索引擎图标，必填 |
| `color` | | 名称颜色 |
| `enabled` | | 设为 `false` 时隐藏 |

### `menu[]`

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `name` | ✅ | 按钮文字 |
| `url` | ✅ | 站内路径（`/about`）或完整网络地址 |
| `color` | | 文字颜色 |
| `enabled` | | 设为 `false` 时隐藏 |

## 随机一言

语料在 `public/quotes.txt`，一行一句，每次加载随机取一条。
想换内容直接改这个文件；想关掉，去后台「站点设置」取消勾选「显示随机一言」。

## 图标规则

图标缓存有一个额外规则：**换图标要换文件名**，否则浏览器与 CDN 会继续用旧图。

![图标为什么要换文件名](images/diagram-icon-cache.svg)


- **链接 / 分类**：图标可以留空，前台显示默认图标（链接 🔗、分类 📁）；
- **搜索引擎**：图标必填；
- 后台编辑链接时可以点「获取标题和图标」自动抓取，抓错了再手改。

## 改坏了怎么办

1. 提交前本地跑一次（有 Node 环境时）：`npm run check:data`
2. EdgeOne 构建时也会跑（`prebuild`），有错直接拦下并告诉第几行
3. 线上已坏：GitHub → `data/nav.json` → **History** → 找回上一版
4. 本地坏：`git checkout data/nav.json`

## 常见错误

| 报错 | 原因 |
| --- | --- |
| `JSON 语法错误：第 N 行附近` | 多了/少了逗号、引号没配对、最后一项带了逗号 |
| `url 必须以 http:// 或 https:// 开头` | 写成了 `www.example.com` |
| `categories 必须是非空数组` | 分类被删空了 |
| `theme.skin 不是 src/skins 下的皮肤` | 皮肤 id 写错，参考 `src/skins/` 目录名 |
| `theme.palette 不在皮肤的配色里` | 该皮肤没有这个配色，参考它的 `skin.json` |
