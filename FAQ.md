# 常见问题

> 操作界面不熟悉时，可对照 [截图清单](截图清单) 的图示逐步操作。

## 保存后页面没变化？

后台保存 = **提交到 GitHub → 触发构建**，不是即时生效：

1. 等约 1 分钟；
2. 打开 EdgeOne 项目 → **部署记录**，看那次构建是否成功；
3. 构建失败常见原因是 `data/nav.json` 语法错误（构建日志会指出行号）。

## `/admin` 打不开或登录不上？

- 确认环境变量有 `ADMIN_PASSWORD`；
- 改过环境变量后必须**重新部署**；
- 登录态存在浏览器，换设备要重新登录。

## 保存时提示「服务端 GITHUB_TOKEN 未配置」

环境变量里少了 `GITHUB_TOKEN`（**不能带 `VITE_` 前缀**），或者加了没重新部署。

## 提示「无法验证 / 401」

- `GITHUB_TOKEN` 过期或被撤销；
- Token 没有勾选 `Contents: Read and write`；
- Token 的仓库范围没包含当前仓库。

## 图标不显示 / 一片空白

按这个顺序查：

1. `icon` 写的是本地路径 → 文件是否真的在 `public/sitelogo/`；
2. `icon` 写的是网络地址 → 那个地址是否还能打开（有些站点防盗链）；
3. 没写 `icon` → 会走 `favicon.im/<域名>`，个别站点抓不到就显示名称首字，属于正常兜底。

## 右上角没有显示天气？

天气需要在后台「系统设置 → 天气 API Key」里填写 [WeatherAPI](https://www.weatherapi.com/) 的 Key：

- 未填写：不显示，属于正常；
- Key 无效、额度用尽或网络不可达：自动隐藏，不影响页面；
- Key 会随 `nav.json` 公开（仓库是公开的），建议单独申请、不要复用其他服务的 Key。

## 想加一个搜索引擎

改 `data/nav.json` 的 `engines`，`url` 里用 `%s` 代表搜索词：

```json
{ "id": "ddg", "name": "DuckDuckGo", "url": "https://duckduckgo.com/?q=%s" }
```

## 想从一个分类批量挪几条到另一个分类

直接编辑 `data/nav.json`：把 `sites` 里的对象整段剪切过去。**数组顺序就是显示顺序。**

## 皮肤和配色有什么区别？

- **皮肤**决定布局与渲染形态（引擎是药丸还是圆形图标、卡片几列）；
- **配色**只决定颜色（卡片底色、圆角、阴影、文字色）；
- 明暗与背景属于站点设置，任何皮肤都可用。

两者都在后台「外观」里切换，保存后随构建生效。

## 访客能自己换皮肤吗？

不能。皮肤、配色、明暗、背景都是**站点级设置**，写在 `data/nav.json` 的 `theme` 里，由站长统一配置。

## 为什么右上角时间的数字字形不一样？

时间使用了 LyLme 主题同款的 `Micro` 字体（`src/assets/fonts/MicroExtendFLF.ttf`），属于设计的一部分。

## 想分享自己做的一套皮肤？

皮肤是 `src/skins/<id>/` 一个自包含目录，打包该目录发给别人，解压到同样的位置并重新构建即可，详见 [皮肤开发](Skin-Development)。

## 上游更新了，我要跟吗？

不整枝合并（会把首页改造冲掉）。需要某个修复时用 `cherry-pick`：

```bash
git remote add upstream https://github.com/maodeyu180/mao_nav.git
git fetch upstream
git cherry-pick <commit>
```
