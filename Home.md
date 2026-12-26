# RecipeInk 配方墨水

**[v2.1.0 下载与版本说明](https://github.com/DC1024/RecipeInk/releases/tag/v2.1.0)**　·　[已有数据如何升级](https://github.com/DC1024/RecipeInk/wiki/更新与回退)　·　[产品网站](https://dc1024.github.io/RecipeInk/)　·　[MIT 许可](https://github.com/DC1024/RecipeInk/blob/v2.1.0/LICENSE)

把常做的饮品记在自己的配方库里。开工时选好饮品和杯数，在一张黑白制作卡上看用量与步骤。手机负责配置，平板、浏览器或兼容墨水屏负责展示。

**[安装并做出第一张卡](https://github.com/DC1024/RecipeInk/wiki/快速开始)**　·　**[让三款饮品同时显示](https://github.com/DC1024/RecipeInk/wiki/多饮品同屏)**　·　**[为我的屏幕选接收方式](https://github.com/DC1024/RecipeInk/wiki/屏幕与方向)**

![800×480 的单页示例，金汤力、莫吉托和教父并排展示](https://raw.githubusercontent.com/DC1024/RecipeInk/a2d06f3206200048ad64f71fdd893e0d10ef319b/docs/screens/together-landscape.png)

上图使用三款示例饮品。三份原方都没有填写份数，所以每栏都标有「原量」。[看制作台设置](https://raw.githubusercontent.com/DC1024/RecipeInk/a2d06f3206200048ad64f71fdd893e0d10ef319b/docs/screens/together-workbench.png) · [看同一组饮品的竖屏效果](https://raw.githubusercontent.com/DC1024/RecipeInk/a2d06f3206200048ad64f71fdd893e0d10ef319b/docs/screens/together-portrait.png)

## 从你现在要做的事开始

| 我想做什么 | 打开哪一页 |
| --- | --- |
| 第一次运行，先用电脑试一杯 | [快速开始](https://github.com/DC1024/RecipeInk/wiki/快速开始) |
| 记录比例、按杯换算、保留最近三版 | [配方与历史](https://github.com/DC1024/RecipeInk/wiki/配方与历史) |
| 批量核对译名、把盎司换成毫升 | [配方本地化](https://github.com/DC1024/RecipeInk/wiki/配方本地化) |
| 改常用译名、离线查找、把配方打包分享 | [词典与离线配方包](https://github.com/DC1024/RecipeInk/wiki/词典与离线配方包) |
| 查 56 份内置配方，比较中文公开源和咖啡方案 | [搜索与收录](https://github.com/DC1024/RecipeInk/wiki/搜索与收录) |
| 复现官网的冰拿铁，或上传自己的图片 | [饮品插画](https://github.com/DC1024/RecipeInk/wiki/饮品插画) |
| 同时做几杯，核对总用量，保存常用组合 | [多饮品同屏](https://github.com/DC1024/RecipeInk/wiki/多饮品同屏) |
| 选择横竖屏、单键、无键或 USB 导图 | [屏幕与方向](https://github.com/DC1024/RecipeInk/wiki/屏幕与方向) |
| 用模拟器配对，测试刷新和离线翻页 | [配对与取图](https://github.com/DC1024/RecipeInk/wiki/配对与取图) |
| 迁移数据，或把服务更新到新版 | [备份与恢复](https://github.com/DC1024/RecipeInk/wiki/备份与恢复) · [更新与回退](https://github.com/DC1024/RecipeInk/wiki/更新与回退) |
| 排查无法保存、无法连接或显示旧图 | [常见问题](https://github.com/DC1024/RecipeInk/wiki/常见问题) |
| 阅读源码、跑测试、接入自己的客户端 | [开发指南](https://github.com/DC1024/RecipeInk/wiki/开发指南) |

## 开始之前，先了解三件事

- **初始配方库为空。** 可从[内置配方](https://github.com/DC1024/RecipeInk/wiki/搜索与收录)收录，也可直接手填，或从 [示例目录](https://github.com/DC1024/RecipeInk/tree/main/examples) 导入 JSON。日常录入、本地搜索、版本历史和制作卡都可以离线使用，无需模型密钥。
- **保存后要在屏端更新。** 浏览器可以在线同步。兼容的墨水屏要主动取图，图片导入设备则需重新导入。能独立保图的设备在确认换图后可以关闭配置服务。
- **先确认设备能力。** 当前已验证网页阅读、黑白 PNG 输出与取图协议模拟。实体屏、固件和厂商工具仍需逐型号验证。没有墨水屏也能完成全部入门练习。

文档基于 [多饮品同屏版本 a2d06f3](https://github.com/DC1024/RecipeInk/commit/a2d06f3206200048ad64f71fdd893e0d10ef319b)。[查看对应构建](https://github.com/DC1024/RecipeInk/actions/runs/51369037008) · [获取公开镜像](https://github.com/DC1024/RecipeInk/pkgs/container/recipeink) · [反馈问题](https://github.com/DC1024/RecipeInk/issues)
