---
layout: post
title: Anime Garden：把四个动画资源站装进 AI 助手
date: 2026-12-28
categories: acg
---

![Anime Garden](https://animes.garden/twitter.jpg)

找动画资源的老办法，是挨个打开動漫花園、蜜柑计划、萌番组、ANi，一个站一个站搜，字幕组和规格还得自己对。[Anime Garden](https://animes.garden/) 把这四个站的资源聚合到了一起，一次搜索全站出结果。更特别的是，它给 AI 助手留了接口，找番可以聊着来。

## 它是什么

Anime Garden 是動漫花園的第三方镜像站兼动画 BT 资源聚合站，作者是 [yjl9903](https://github.com/yjl9903)，项目在 GitHub 开源，约 1.5k Star，AGPL-3.0 协议。它本身不存资源，只做聚合和检索，资源来自四个站：動漫花園、蜜柑计划、萌番组、ANi。

四个站里，蜜柑计划、萌番组、ANi 基本只发动画，動漫花園是个开放的 BT 索引，除了动画还有音乐、漫画、游戏、日剧等分类。所以在 Anime Garden 里搜到 ASMR 之类的东西，基本都是動漫花園那边的。漫画类资源它收录得很少，找漫画不要指望它。

## 三种接入方式

官网的 [Skills / MCP 页面](https://animes.garden/skills) 给了三种把 Anime Garden 带进 AI 助手的方法。

一是装 Skill。支持 Agent Skills 的助手用一条命令安装：

```
npx skills add https://github.com/yjl9903/AnimeGarden --skill animegarden
```

装好之后直接对助手说「使用 AnimeGarden 查找某番第一话资源」，它会按字幕组、规格、大小整理成表格，还带播放和下载链接。也可以按字幕组筛选，或者问最近发布了什么。

二是接 MCP。支持 MCP 的客户端把远程地址填进去即可，不用在本地跑服务：

```
https://api.animes.garden/mcp
```

三是插件。DeepSeek Harness 用户可以从 npm 安装 dsh-plugin-animegarden。

不用 AI 的话，[官网](https://animes.garden/) 本身就能直接搜，公开 API 也不需要注册和密钥。

## 实际体验

我让助手装上 Skill 实测了一次。搜番名能按集数、字幕组、规格、大小列出各版本，筛选条件可以叠加，比如只要某个字幕组的、按发布时间排序。搜不到的时候它会放宽条件再试，并说明改了哪一项。

有一点提醒：Skill 附带的 PikPak 下载说明里有作者的邀请码，是可选的推广位，不用 PikPak 就完全不受影响。下载用什么客户端，按自己的习惯来。

## 适合谁

适合追番时要在几个站之间来回找、想按字幕组和规格快速对比版本的人。已经在用 AI 助手的人收益最大，找番从开网页变成一句话。不用 AI 的话，把它当四个站的统一搜索入口也够用。

- 官网：[animes.garden](https://animes.garden/)
- Skills / MCP 说明：[animes.garden/skills](https://animes.garden/skills)
- 开源仓库：[yjl9903/AnimeGarden](https://github.com/yjl9903/AnimeGarden)
