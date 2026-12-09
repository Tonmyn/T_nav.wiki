# 部署到 EdgeOne Makers

> 目标：把一个 fork 出来的仓库，部署成能访问的导航站，并让 `/admin` 后台能保存数据。
> 全程在网页上操作，不需要本地环境。

![推送之后发生了什么](images/diagram-deploy-flow.svg)

> 需要对照界面操作时，见 [截图清单](截图清单)；其中 P0 截图覆盖了 Fork、Token、导入项目、构建配置、环境变量与首次部署。


## 0. 前置条件

- 一个 GitHub 账号（仓库放在自己的账号下，后台写回需要该仓库的写权限）
- 一个腾讯云账号（EdgeOne Makers 用腾讯云登录）
- 一个域名（可选但**强烈建议**，原因见 §5）

## 1. Fork 仓库

1. 打开 <https://github.com/Tonmyn/T_nav>
2. 右上 **Fork** → 选自己的账号
3. 建议改名（Settings → Repository name），例如 `t-nav`
4. 记下两个值：**用户名**、**仓库名**，后面要用
5. 记下**默认分支名**（`master` 或 `main`，在仓库首页能看到）

> 本项目骨架源自 [mao_nav](https://github.com/maodeyu180/mao_nav)，但首页、后台与皮肤体系已重写；
> 跟上游更新时不要整枝合并，必要时用 `cherry-pick`。

![Fork 按钮](images/github-fork.png)

## 2. 创建 GitHub Token（让后台能保存）

后台保存 = 通过 GitHub API 提交一次 commit，所以需要一个**只能写这一个仓库**的 Token。

1. 打开 <https://github.com/settings/personal-access-tokens/new>（Fine-grained token）
2. **Repository access** → Only select repositories → 只勾选刚 fork 的仓库
3. **Permissions** → Repository permissions：
   - `Contents: Read and write`（必须）
   - `Metadata: Read-only`（自动带上）
4. 生成，复制 `github_pat_...`（只显示一次）

> 不要用经典 Token（权限太大）；不要把这个值写进仓库或发给任何人。

![创建 Fine-grained Token](images/github-token-entry.png)

![只选择目标仓库并勾选 Contents 权限](images/github-token-perms.png)

## 3. 在 EdgeOne 创建项目

1. 打开 <https://pages.edgeone.ai/> 或腾讯云控制台 → **EdgeOne Makers**
2. 新建项目 → **导入 Git 仓库** → 授权 GitHub → 选择 fork 后的仓库

![控制台新建项目](images/edgeone-console.png)

![导入 Git 仓库](images/edgeone-import.png)

3. 构建配置（下图同时包含**构建设置**与**环境变量**区域）：

| 项 | 值 |
| --- | --- |
| 框架预设 | Vite |
| 根目录 | `/` |
| 生产分支 | `master`（以实际默认分支为准） |
| 构建命令 | `npm run build` |
| 输出目录 | `dist` |
| 安装命令 | `npm ci`（平台默认可能显示 `npm install`，不用改；仓库 `edgeone.json` 会声明 `npm ci`） |
| Node 版本 | `22.x`（仓库里的 `edgeone.json` 已声明 22.11.0） |

![构建设置与环境变量](images/edgeone-build-env.png)

4. 加速区域：按域名情况选（见 §5）
5. 在同一个页面下方的「环境变量」区域添加变量（见 §4），然后点「开始部署」
6. 等待 1–3 分钟完成首次部署

## 4. 配置环境变量

**项目设置 → 环境变量**，逐个添加（改完要重新部署才生效）。首次创建项目时，该区域就在构建配置页下方（见 §3 的截图红框）。

| 变量 | 示例 | 说明 |
| --- | --- | --- |
| `VITE_GITHUB_OWNER` | `tonmyn` | GitHub 用户名 |
| `VITE_GITHUB_REPO` | `t-nav` | 仓库名 |
| `VITE_GITHUB_BRANCH` | `master` | **以仓库默认分支为准** |
| `GITHUB_OWNER` | 同上 | 服务端写回用 |
| `GITHUB_REPO` | 同上 | 服务端写回用 |
| `GITHUB_BRANCH` | 同上 | 服务端写回用 |
| `GITHUB_TOKEN` | `github_pat_...` | 第 2 步生成的 Token |
| `ADMIN_PASSWORD` | 自己定 | `/admin` 登录密码 |

要点：

- **带 `VITE_` 前缀的会被打进前端代码**，只能放公开信息（用户名、仓库名）；
- **`GITHUB_TOKEN` 和 `ADMIN_PASSWORD` 绝对不能加 `VITE_` 前缀**；
- 环境变量的值有长度上限（1000 字节），正常 Token 够用；
- 改完环境变量后，**必须重新部署一次**才生效。

## 5. 域名与备案

默认的项目域名/部署域名在中国大陆网络下**只有 3 小时有效的预览链接**，过期返回 401。所以：

| 加速区域 | 能否用默认域名 | 自定义域名 |
| --- | --- | --- |
| 中国大陆 / 全球 | 只能拿 3 小时预览链接 | **必须完成 ICP 备案** |
| 全球（不含中国大陆） | 同上 | 免备案，但**没有大陆节点** |

操作：项目设置 → 域名 → 绑定自定义域名 → 按提示在 DNS 加 CNAME → 等证书签发。

> 域名托管在 Cloudflare 的**根域名**无法直接添加，用子域名（如 `nav.example.com`）。

## 6. 验收清单

首次部署成功后，在「构建部署」页可以看到状态、分支与提交信息：

![部署记录](images/edgeone-deployments.png)

- [ ] 首页能打开，分类与链接正常显示
- [ ] 图标正常（本地 / 网络 / favicon 兜底）
- [ ] 搜索框回车能跳转对应搜索引擎
- [ ] `/admin` 能登录
- [ ] 后台改一个链接 → 保存 → 等 1 分钟 → 首页变了
- [ ] 后台「外观」能切换皮肤与配色，前台生效
- [ ] 手机打开正常

## 7. 排错

| 现象 | 排查 |
| --- | --- |
| 构建失败：`check-nav-data` 报错 | 按提示的行号改 `data/nav.json`（多逗号/少引号/URL 没协议） |
| 构建失败：Node 版本 | 确认 `edgeone.json` 的 `nodeVersion` 是 `22.11.0` |
| 首页 404 | 输出目录必须是 `dist`（不是 `dist/` 之外的其他名字） |
| `/admin` 保存报「服务端 GITHUB_TOKEN 未配置」 | 环境变量少了 `GITHUB_TOKEN`，或没重新部署 |
| 保存报 401 / 无法验证 | `ADMIN_PASSWORD` 是否配置；登录是否过期 |
| 保存成功但首页没变 | 等 1 分钟构建完成；或看 EdgeOne 部署记录是否失败 |
| 图标不显示 | 本地图标路径对不上 `public/sitelogo/`；不写 `icon` 会自动走 favicon |
| 默认域名打开 401 | 预览链接过期，用自定义域名或重新生成预览 |

## 8. 回滚

- **整站**：EdgeOne → 部署记录 → 选上一版 → 回滚
- **数据**：GitHub → `data/nav.json` → History → 找回上一版
- **代码**：`git revert <commit>`
