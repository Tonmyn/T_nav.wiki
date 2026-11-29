# 皮肤开发

一套皮肤 = `src/skins/` 下的**一个自包含目录**。新增皮肤只需复制目录、改配置与布局，不需要动主代码。

两套内置皮肤的对比：默认（药丸引擎）与紧凑（圆形图标、10 列卡片）。

![紧凑皮肤示例](images/skin-compact.png)

## 目录结构

```
src/skins/
├── base.css              # 全局令牌与明暗覆盖（皮肤共用）
├── manifests.js          # 皮肤清单：读取各 skin.json，供后台下拉使用
├── index.js              # 注册表：把 skin.json 与 Layout.vue 组装成组件
├── default/              # 默认皮肤
│   ├── skin.json         # 元信息 + 配色列表 + 是否支持明暗
│   ├── Layout.vue        # 首页布局组件（含自己的样式）
│   └── palettes/         # 该皮肤自带的配色
│       ├── flat.css
│       ├── glass.css
│       ├── ink.css
│       └── paper.css
└── compact/              # 紧凑皮肤（示例）
    ├── skin.json
    ├── Layout.vue
    └── palettes/compact.css
```

## skin.json 字段

```json
{
  "id": "default",
  "name": "默认",
  "version": "1.0.0",
  "author": "T-Nav",
  "description": "壁纸背景、居中大标题、引擎药丸与大搜索框、分类卡片网格",
  "preview": "",
  "supportsMode": true,
  "defaultPalette": "flat",
  "palettes": [
    { "id": "flat", "name": "极简" },
    { "id": "glass", "name": "玻璃" }
  ],
  "backgrounds": []
}
```

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `id` | ✅ | 唯一标识，建议与目录名一致，写入 `theme.skin` |
| `name` | ✅ | 后台「皮肤」下拉显示的名称 |
| `version` | | 皮肤自身版本号 |
| `author` | | 作者或来源 |
| `description` | | 一句话说明 |
| `supportsMode` | | 是否提供明暗切换，默认 `true` |
| `defaultPalette` | ✅ | 默认配色 id，必须在 `palettes` 中 |
| `palettes` | ✅ | 配色列表；只有一项时后台置灰 |
| `backgrounds` | | 额外背景选项，追加在「Bing 每日 / 纯色」之后 |

## Layout.vue 约定

- 负责渲染**完整首页**：背景、顶栏、标题区、引擎、搜索、分类卡片、页脚；
- 数据来自 `@/mock/navigation_data` 与 `@/composables/useNavigation`，不要直接读写文件；
- 样式写在组件内或皮肤目录的 CSS 中，**不要修改 `base.css` 和别人的 palette**；
- 图标尺寸建议 42px 左右（外框），列数越多可以适当缩小，但不宜低于 36px。

配色 CSS 需要用皮肤 + 配色双重限定：

```css
:root[data-skin='default'][data-palette='ink'] {
  --card-bg: #161c26;
  --site-text: #e5e7eb;
}
```

## 新增一套皮肤

```bash
cp -r src/skins/default src/skins/my-skin
```

1. 修改 `src/skins/my-skin/skin.json` 的 `id`、`name`、`description`（`id` 与目录名一致）；
2. 修改 `Layout.vue` 的结构与样式，或替换 `palettes/` 下的配色文件；
3. 本地预览：`npm run dev`，后台「外观 → 皮肤」切到新皮肤；
4. 构建验证：`npm run build`。

构建时会自动发现新目录，**不需要改 `index.js`**。

## 分享与安装

```bash
# 打包
zip -r my-skin.zip src/skins/my-skin
```

安装：解压到 `src/skins/<目录名>/`，确认 `skin.json` 的 `id` 与目录名一致，重新构建部署。

> 本项目是 Vue + Vite，皮肤在**构建时**打包；与 PHP 模板「上传即生效」不同，安装新皮肤必须重新构建一次。

## 约定

- 不要在皮肤里写死颜色，优先使用 `base.css` 的令牌；
- 不要在皮肤里放账号、Token、密码；
- 皮肤只影响前台首页，不影响管理后台与数据层。
