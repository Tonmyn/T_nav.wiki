# 让 AI 助手接手项目

仓库根目录的 [`AGENTS.md`](https://github.com/Tonmyn/T_nav/blob/master/AGENTS.md) 是一份**面向 AI 助手**的操作说明：项目结构、数据模型、图标规范、缓存策略、安全边界与常见任务都写在里面。

把这份文件交给 AI 助手，再提供一个只有该仓库写权限的 GitHub Token，助手就可以代为维护数据、图标与页面。

![从 Fork 到上线](images/diagram-fork-flow.svg)


## 接手 5 步（AI 上岗检查）

新接手的 AI 建议先完成这五步，再动业务数据：

| 步骤 | 命令 / 动作 | 目的 |
| --- | --- | --- |
| 1 | `git clone <仓库地址>`，切到默认分支 | 拿到代码与数据 |
| 2 | 读 `AGENTS.md`，浏览 `data/nav.json` 与 `src/skins/` | 了解结构 |
| 3 | `npm ci` | 安装依赖（无 Node 环境可跳过，但会失去本地验证） |
| 4 | `npm run check:data && npm run build` | 确认基线可构建 |
| 5 | `git commit --allow-empty -m "chore: 验证写权限" && git push` | 确认 Token 有写权限 |

五步通过后即可按 `AGENTS.md` 第 12 节的常见任务开始改数据。

常见失败：`401/403` 多为 Token 权限或仓库范围不对；`check:data` 报错说明数据本身有问题；`build` 失败先解决依赖或语法。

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

## 更换图标的方法

图标文件由 EdgeOne 缓存一年（`/sitelogo/*` 为 `immutable`），**同名文件改了也不会生效**。因此替换图标必须换一个文件名，让浏览器把它当成新资源。

### 推荐流程

1. **下载目标图标**：优先方形、≥64px（128px 最佳），矢量 SVG 更好；
2. **起一个新文件名**：例如 `sitelogo/mail163_180.png`、`sitelogo/tuguaishou_144.png`；
   - 不要把新图直接覆盖旧文件；
   - 后台「选择图片」上传会自动生成 `<时间戳>.png`，等价于换名；
3. **更新 `data/nav.json`**：把对应条目的 `icon` 改成新路径；
4. **本地校验**：`npm run check:data` 与 `npm run build`；
5. **删除旧文件**（可选）：确认没有条目再引用后删除，避免仓库膨胀；
6. **提交推送**：EdgeOne 自动构建，完成后刷新即可看到新图，无需清理 CDN。

### 示例

```bash
# 1. 存成新文件名
cp ~/Downloads/icon.png public/sitelogo/example_128.png

# 2. 更新数据（把旧路径换成新路径）
#    "icon": "sitelogo/example_128.png"

# 3. 校验并构建
npm run check:data
npm run build
```

### 给 AI 的提示词

```text
把「常用导航」里某个站点的图标换成 <图片地址>：
按 AGENTS.md 的图标规范，存成新文件名，
更新 data/nav.json，跑 check:data 与 build，然后提交推送。
```

### 常见问题

- **换了图但页面没变**：检查 `icon` 是否仍指向旧文件名，或浏览器缓存了旧页面（强刷一次）；
- **图标模糊**：源图太小。优先找站点自己的 `apple-touch-icon`、`/favicon.ico` 中的最大尺寸，或用方形矢量图标；
- **想批量替换**：逐个换名会导致 JSON 多处修改，建议写脚本统一处理，并在提交前用 `check:data` 校验。

## 与部署的关系

助手完成修改并推送后，EdgeOne 会自动构建（约 1–3 分钟）。构建完成后刷新页面即可看到变化；图标更换使用新文件名时不需要清理 CDN 缓存。

## 相关页面

- [部署到 EdgeOne Makers](Deploy-EdgeOne-Makers)
- [数据维护](Data-Maintenance)
- [皮肤、配色与背景](Themes-and-Background)
- [皮肤开发](Skin-Development)
