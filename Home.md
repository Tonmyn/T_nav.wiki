# T-Nav · Tonmyn 的导航页

个人网址导航站，部署在腾讯云 **EdgeOne Makers**（原 EdgeOne Pages）。
分类卡片 + 多引擎搜索 + 可换皮肤与配色 + Bing 每日背景；可选右上角天气与搜索联想。所有链接都在一个可手改的 JSON 文件里。

![从 Fork 到上线](images/diagram-fork-flow.svg)


![首页](images/home.png)

## 快速导航

| 页面 | 内容 |
| --- | --- |
| **[部署到 EdgeOne Makers](Deploy-EdgeOne-Makers)** | 从 fork 到上线，含环境变量、Token、域名、排错 |
| **[数据维护](Data-Maintenance)** | `data/nav.json` 怎么改、字段含义、改坏了怎么回滚 |
| **[皮肤、配色与背景](Themes-and-Background)** | 三层界面设置：皮肤（布局）/ 配色 / 明暗与背景 |
| **[皮肤开发](Skin-Development)** | 新增一套皮肤，或把皮肤打包分享给别人 |
| **[让 AI 助手接手](AI-Assistant)** | 用 GitHub Token 把维护工作交给 AI，含安全边界 |
| **[天气与搜索联想](Weather-and-Suggest)** | 可选的天气显示与搜索联想：开启方式、缓存与常见现象 |
| **[常见问题](FAQ)** | 保存不生效、图标不显示、天气与联想不显示等 |

## 这个项目从哪来

- 工程骨架 fork 自 [猫猫导航（mao_nav）](https://github.com/maodeyu180/mao_nav)（MIT）：沿用其数据写回、管理后台与 EdgeOne 部署方式。
- 首页布局与交互参考 [LyLme Spage](https://gitee.com/LyLme/lylme_spage)，时钟字体也取自其主题。
- 部分代码由 DSH（DeepSeek Harness）生成。
- 上游代码版权归原作者，详见仓库 `LICENSE`。

## 一句话原理

```
本地改 data/nav.json ──► git push ──► EdgeOne 构建 ──► 全球边缘节点
   （或后台点保存）      （或 /admin 代为提交）
```

访客不经过 GitHub；GitHub 只是**数据源 + 版本库**。

> 当前仓库是公开仓库：不要把私密链接、密码等敏感内容写进 `data/nav.json`。
