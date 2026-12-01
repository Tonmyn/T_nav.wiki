# 让 AI 助手接手项目

仓库根目录的 [`AGENTS.md`](https://github.com/Tonmyn/T_nav/blob/master/AGENTS.md) 是一份**面向 AI 助手**的操作说明：项目结构、数据模型、图标规范、缓存策略、安全边界与常见任务都写在里面。

把这份文件交给 AI 助手，再提供一个只有该仓库写权限的 GitHub Token，助手就可以代为维护数据、图标与页面。

## 使用步骤

1. **Fork 仓库**：在 GitHub 上 fork `Tonmyn/T_nav` 到自己的账号；
2. **生成 Token**：GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained**：
   - Repository access：只选 fork 后的仓库；
   - Permissions：`Contents: Read and write`（Metadata 会自动只读）；
   - 复制生成的 `github_pat_...`；
3. **交给助手**：把仓库地址、Token 与 `AGENTS.md` 一起提供，并说明要做什么；
4. **撤销 Token**：不再需要时立即在 GitHub 删除，避免长期暴露。

## 提示词示例

```text
仓库：https://github.com/<你的用户名>/<仓库名>
分支：master
说明：先读仓库根目录的 AGENTS.md，按里面的约定操作。
Token 只用于仓库读写，不要写入任何文件或提交。

任务：把「常用导航」里的图标换成 128px 方形图标，
并在本地验证通过后提交推送。
```

## 助手可以做的事

| 类型 | 例子 |
| --- | --- |
| 数据维护 | 增删链接、调整分类与顺序、修改标题与页脚 |
| 图标处理 | 抓取高清图标、压缩、按新文件名替换以避开缓存 |
| 皮肤 | 新增或调整皮肤与配色，更新 `skin.json` |
| 文档 | 更新 README、wiki、注释 |
| 验证 | 本地构建、截图核对、检查数据格式 |

## 边界与安全

- **Token 只存在于运行环境**：助手不应把它写进仓库、日志或对话输出；
- **公开仓库不放私密数据**：密码、私密链接、个人隐私都不要写进 `data/nav.json`；
- **高风险操作先确认**：删除文件、批量替换、强制推送、修改部署配置，应先征求仓库所有者同意；
- **数据以仓库为准**：后台保存与手动编辑可能冲突，提交前先拉取最新版本。

## 与部署的关系

助手完成修改并推送后，EdgeOne 会自动构建（约 1–3 分钟）。构建完成后刷新页面即可看到变化；图标更换使用新文件名时不需要清理 CDN 缓存。

## 相关页面

- [部署到 EdgeOne Makers](Deploy-EdgeOne-Makers)
- [数据维护](Data-Maintenance)
- [皮肤、配色与背景](Themes-and-Background)
- [皮肤开发](Skin-Development)
