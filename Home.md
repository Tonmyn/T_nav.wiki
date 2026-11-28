# T-Nav · Tonmyn 的导航页

个人网址导航站，部署在腾讯云 **EdgeOne Makers**（原 EdgeOne Pages）。
分类卡片 + 多引擎搜索 + 换肤 + Bing 每日背景；所有链接都在一个可手改的 JSON 文件里。

## 快速导航

| 页面 | 内容 |
| --- | --- |
| **[部署到 EdgeOne Makers](Deploy-EdgeOne-Makers)** | 从 fork 到上线，含环境变量、Token、域名、排错 |
| **[数据维护](Data-Maintenance)** | `data/nav.json` 怎么改、字段含义、改坏了怎么回滚 |
| **[换肤与背景](Themes-and-Background)** | 四套皮肤、明暗模式、Bing 每日背景的实现与开关 |
| **[常见问题](FAQ)** | 保存不生效、图标不显示、构建失败、域名 401 等 |

## 这个项目从哪来

- **fork 自 [猫猫导航（mao_nav）](https://github.com/maodeyu180/mao_nav)**（MIT）：沿用其工程骨架、管理后台、GitHub 写回与部署方式。
- 首页布局与交互参考 [LyLme Spage](https://gitee.com/LyLme/lylme_spage)。
- 部分代码由 DSH（DeepSeek Harness）生成。
- 上游代码版权归原作者，详见仓库 `LICENSE`。

## 一句话原理

```
本地改 data/nav.json ──► git push ──► EdgeOne 构建 ──► 全球边缘节点
   （或后台点保存）      （或 /admin 代为提交）
```

访客不经过 GitHub；GitHub 只是**数据源 + 版本库**。