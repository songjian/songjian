<a href="https://songjian.org/"><img src="./assets/studio-zh.png" width="100%" alt="你好，我是宋健（sj），全栈开发者、数据系统工程师。点击访问 songjian.org"></a>

<p align="center">
  <strong><a href="https://songjian.org/">个人主页</a></strong> ·
  <a href="mailto:hi@songjian.org">hi@songjian.org</a> ·
  <a href="https://x.com/songjian_dev">X</a> ·
  <a href="./README.md">English</a>
</p>

2005 年，我写下了[第一个 Web 应用](https://github.com/songjian/ejob)。现在我围绕 Telegram 公开数据做产品。后台要持续更新数百万条记录，前台要让人从中找到一条具体的帖子。这两端都是我的日常工作。

## 我在做的产品

### [Telefast](https://telefast.org/) · 分布式数据采集与同步

有的频道每分钟都发帖，有的一周才更新一次。我在 Telefast 里按频道活跃度调度采集任务。活跃频道能更快更新，低频频道也少了许多无效请求。

多个采集节点分头获取新帖。近期数据按时间分区存入 PostgreSQL，历史数据以 Parquet 格式归档。开发者可以通过只读 API 查询数据。

[接入指南与示例](https://github.com/songjian/telefast-api/blob/main/README.zh-CN.md) · [API 文档](https://api.telefast.org/docs)

### [TGfind](https://tgfind.io/) · Telegram 公开数据搜索与分析

我负责 TGfind 的架构设计和日常开发。它收录了 **160 万多个公开频道、群组、机器人和小程序**，覆盖 **190 多个国家和地区**，日均浏览量超过 **8 万次**，每天处理 **300 多万次请求**。

一个频道一夜之间多了几千名订阅者，读者也变多了吗？用 TGfind 可以对照订阅增长和帖子阅读量，再沿着提及和转发记录，找到带来关注的原帖。跨语言调研时，还可以阅读支持 10 种语言的 AI 频道摘要。

[体验 TGfind](https://tgfind.io/) · [在 GitHub 查看使用案例](https://github.com/songjian/TGfind/blob/main/README.zh-CN.md)

## 开源项目

我写了 [**cnstats**](https://github.com/songjian/cnstats)，用 Python 或命令行就能查询中国国家统计局的公开数据。[从 PyPI 安装](https://pypi.org/project/cn-stats/)

## 联系我

欢迎联系我，聊聊远程全栈与数据工程岗位、架构咨询或产品合作。如果你也在做搜索或数据分析产品，可以直接[给我写信](mailto:hi@songjian.org)。
