<a href="https://songjian.org/"><img src="./assets/studio-en.png" width="100%" alt="Hi, I’m Songjian (sj). Full-stack and data systems engineer. Visit songjian.org"></a>

<p align="center">
  <strong><a href="https://songjian.org/">Portfolio</a></strong> ·
  <a href="mailto:hi@songjian.org">hi@songjian.org</a> ·
  <a href="https://x.com/songjian_dev">X</a> ·
  <a href="./README.zh-CN.md">简体中文</a>
</p>

I wrote my [first web app](https://github.com/songjian/ejob) in 2005. Today I build tools for working with public Telegram data, from the systems that keep millions of records up to date to the search interface people use to find a single post.

## What I’m building

### [Telefast](https://telefast.org/) · Distributed data collection and sync

A busy channel might publish every minute. Another might post once a week. I built Telefast to schedule updates based on activity, so collectors can spend more time on channels that have changed.

Independent collectors fetch new posts. PostgreSQL stores recent data in time partitions, and older records move to Parquet archives. Developers can query the data through a read-only API.

[API guide and examples](https://github.com/songjian/telefast-api) · [API reference](https://api.telefast.org/docs)

### [TGfind](https://tgfind.io/) · Search and analytics for public Telegram communities

I designed and maintain TGfind. It indexes **1.6M+ channels, groups, bots, and Mini Apps** across **190+ countries and regions**. The site serves **80K+ pageviews** and handles **3M+ requests** a day.

If a channel gains thousands of subscribers overnight, did its readership grow too? TGfind lets you compare subscriber growth with post views, then trace mentions and forwards back to the posts that drew attention. AI summaries are available in ten languages.

[Explore TGfind](https://tgfind.io/) · [See examples on GitHub](https://github.com/songjian/TGfind)

## Open source

[**cnstats**](https://github.com/songjian/cnstats) is my Python library and command-line tool for retrieving public data from China’s National Bureau of Statistics. [Install from PyPI](https://pypi.org/project/cn-stats/)

## Get in touch

I’m open to remote senior engineering roles, architecture consulting, and product partnerships. If you’re building a search or analytics product, [tell me what you’re working on](mailto:hi@songjian.org).
