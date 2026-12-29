---
layout: post
title: "Mihon 使用教程：本体、插件和图源不是一回事"
date: 2026-12-29
categories: guides
---
很多人装完 Mihon 的第一反应是：漫画在哪里？

答案是，装完本来就没有漫画。Mihon 只是一个阅读器，本体不带任何内容。搞懂这一点，后面的步骤就顺了；搞不懂，装多少次都会卡在同一个地方。

先说明演示环境：这篇的截图是在电脑的雷电模拟器里实装 Mihon v0.21.3 截的，简体中文界面。菜单位置和真机一致，速度和发热之类的表现不代表真机。

## 先分清四个词

Mihon 中文界面的叫法和很多旧教程不一样，先对齐：旧教程说的「扩展仓库」，现在叫「插件商店」；「扩展」叫「插件」；「来源」叫「图源」。下面统一用界面上的叫法。

| 词 | 是什么 | 类比 |
| --- | --- | --- |
| 本体 | Mihon 这个 App 本身，负责书架、阅读、下载、备份 | 空书架加阅读器 |
| 插件商店 | 一个网址，里面列着很多插件的下载信息 | 应用商店的货架清单 |
| 插件 | 一个小 APK，负责对接某一个漫画网站 | 插头 |
| 图源 | 装好插件之后，Mihon 里出现的一个可浏览的站点入口 | 插上电的频道 |

顺序不能乱：先加插件商店，商店里才有插件可装；装了插件，图源页里才会出现站点；进了站点，才能搜漫画、加书架。

只装本体就想看漫画，等于买了书架指望它自己长出书来。

## 第一步：下载安装本体

只从两个地方下：[Mihon 官网](https://mihon.app/) 的下载页，或者项目在 GitHub 上的 Releases。Mihon 不上 Google Play，应用商店里搜到的同名 App 基本都是冒牌的，不要下。

截至 2026 年 12 月，最新稳定版是 v0.21.3（2026 年 10 月 25 日发布），要求 Android 8.0 以上。普通用户下稳定版就行，Nightly 是开发预览版，别拿主力机试。

安装 APK 时系统会提示允许「安装未知应用」，这是安卓对商店外安装的常规拦截，给浏览器或文件管理器开这个权限后返回继续安装即可。装完建议把这个权限关回去。

第一次打开会走一遍引导，先选主题，之后还有应用安装权限、后台运行权限等几项，按提示给就行，稍后也能在设置里改。

<p align="center"><img src="https://cdn.jsdelivr.net/gh/kirie229/picgo-images-hosting@main/mihon-01-first-launch.jpg" alt="Mihon 首次启动的欢迎页" width="360"></p>

## 第二步：首次设置

界面语言在「更多 → 设置 → 外观 → 应用语言」里改，选简体中文后整个界面都会变，不用另装语言包。系统本身是中文的话，装完默认就是中文界面。

<p align="center"><img src="https://cdn.jsdelivr.net/gh/kirie229/picgo-images-hosting@main/mihon-02-language.jpg" alt="设置外观里的应用语言" width="360"></p>

走完引导进主界面，底部五个页签是书架、更新、历史、浏览、更多。此时书架是空的，浏览里也只有一个本地图源，这都正常，因为插件还没装。

## 第三步：添加插件商店

这是最多人卡住的一步，先说清一个前提：Mihon 官方不提供任何插件商店，也不推荐任何插件。商店都是第三方社区维护的，官方原话是第三方商店和插件能拿到 App 的完整访问权限，可能包含恶意软件。所以只添加自己确认过来源、信得过的商店地址，来路不明的地址不要粘。

下面给三个商店，顺序就是推荐顺序。先加第一个，够用就停，后两个是备用。三个地址我都在模拟器里实测添加成功、能刷出插件。

**首选：Keiyoushi（最推荐）**

社区维护，维护者里有原 Tachiyomi 的贡献者，插件数量最多、更新最勤。我自己在 iOS 的 Tachimanga 里用的也是它。地址整行复制，不要漏字符：

```
https://github.com/keiyoushi/extensions/raw/repo/index.pb
```

注意结尾是 `index.pb`，需要 Mihon 0.20.1 或更新版本。网上很多旧教程写的是 `index.min.json` 结尾的旧地址，那个地址现在只返回「版本过旧」之类的占位条目，照旧教程加完会以为商店是空的。已经加过旧地址的，先删掉旧的，再加上面这个。

**备用一：Yuzono manga-repo**

下游商店，会同步 Keiyoushi 的更新，再加上自己维护的少量插件。Keiyoushi 加不上、或者某个插件在 Keiyoushi 里找不到时，可以试这个。添加成功后在列表里显示的名字是 Yūzōnō：

```
https://github.com/cuong-tran/manga-repo/raw/repo/index.pb
```

**备用二：CopyManga Copy20（中文源专用）**

专门收中文站点的商店，添加成功后显示的名字是 TheNano，含拷貝漫畫、vomic、包子漫畫、漫蛙2 等图源。只看中文漫画、且在 Keiyoushi 里找不到顺手的中文源时再加：

```
https://raw.githubusercontent.com/LittleSurvival/copymanga-copy20/repo/index.min.json
```

这个商店用的还是旧的 `index.min.json` 格式，我在 Mihon v0.21.3 里实测可以正常添加并刷出插件。部分功能需要登录对应站点。它是三个里面维护规模最小的，所以排最后。

三个商店不要无脑全加。商店加得越多，插件列表越长、重名插件越多，更新检查也越慢。实测同时加 Keiyoushi 和 Yūzōnō 时，同一个插件会在列表里出现两次，只是所属商店不同。而且新版 Mihon 里插件只能从它所属的商店安装和更新，同一个插件不要从两个商店各装一次。正确用法是：先只加 Keiyoushi，装好常用的两三个插件；真遇到缺源或商店连不上，再按顺序加备用。

添加路径：

1. 打开「更多 → 设置 → 浏览」
2. 点「插件商店」，此时显示 0 个商店
3. 点右下角「添加」，把上面的地址粘进「商店索引 URL」，再点「添加」

<p align="center"><img src="https://cdn.jsdelivr.net/gh/kirie229/picgo-images-hosting@main/mihon-03-plugin-store.jpg" alt="设置浏览页的插件商店入口" width="360"></p>

<p align="center"><img src="https://cdn.jsdelivr.net/gh/kirie229/picgo-images-hosting@main/mihon-04-add-store.jpg" alt="添加插件商店的输入弹窗" width="360"></p>

添加成功后，商店会以卡片形式出现在列表里。地址必须是 HTTPS 的，格式不对或网络连不上都会添加失败，先检查地址有没有复制全，再检查网络。

<p align="center"><img src="https://cdn.jsdelivr.net/gh/kirie229/picgo-images-hosting@main/mihon-05-stores-added.jpg" alt="三个插件商店添加成功" width="360"></p>

## 第四步：安装插件

商店加好之后，打开「浏览 → 插件」，就能看到商店里全部插件，按语言分组。插件太多时用右上角搜索，按名字找。注意看清插件名下面写的所属商店，同名插件选 Keiyoushi 那个。

<p align="center"><img src="https://cdn.jsdelivr.net/gh/kirie229/picgo-images-hosting@main/mihon-06-search-plugin.jpg" alt="在插件页搜索 MangaDex" width="360"></p>

点插件右侧的下载图标开始安装。第一次装插件时，系统会弹安装确认，点「安装」。如果系统先拦「安装未知应用」，去系统设置里给 Mihon 本身开这个权限，开完返回再点一次。之后再装其他插件，只需要点确认。

装好的插件会出现在列表顶部的「已安装」分组里。

注意两个细节：

- 插件只能从它所属的商店安装和更新，这是新版加的安全限制，防止插件被掉包。换商店等于换一套插件，旧的不会自动迁移。
- 不要一口气装几十个插件。装得越多，更新检查和全局搜索越慢，先装两三个常用的。

## 第五步：确认图源出现

插件装好后，打开「浏览 → 图源」，刚才装的插件会以站点形式出现，按语言分组，本地图源也在这一页。点进某个图源可以看它的热门和最近更新。

<p align="center"><img src="https://cdn.jsdelivr.net/gh/kirie229/picgo-images-hosting@main/mihon-07-sources.jpg" alt="图源页里出现 MangaDex" width="360"></p>

图源页里什么都没有，就说明插件没装上，回到第四步检查，不要在书架里找漫画。

## 第六步：全局搜索找漫画

不用逐个图源点进去搜。浏览页右上角有个地球图标，那是全局搜索，一次搜遍所有已装插件的图源，结果按图源分组列出来。

先说演示用的插件：下面用的是拷贝漫画，它在备用二 TheNano 商店里，在插件页中文分组里搜「拷贝漫画」安装。只装了 Keiyoushi 的 MangaDex 也能搜到《无职转生》，但我实测 MangaDex 简体中文入口里这部是 0 章，搜得到、看不了。这种情况在 Mihon 里很常见，所以选结果时先看章节数，别只看封面。

操作顺序：

1. 打开「浏览」，点右上角地球图标
2. 输入「无职转生」，回车搜索
3. 顶部筛选切到「全部」。默认停在「已置顶」，一个图源都没置顶时结果是空的，这是最容易误以为搜不到的地方
4. 向下翻到拷贝漫画那一组，点第一个《無職轉生》

<p align="center"><img src="https://cdn.jsdelivr.net/gh/kirie229/picgo-images-hosting@main/mihon-08-global-search-clean.jpg" alt="全局搜索无职转生" width="520"></p>

详情页能看到简介、章节列表和总章数，实测这部共 158 章。先点左上角爱心「添加到书架」，之后更新、阅读进度、下载都归 Mihon 管。再点右下角「开始」从第一话读起，或者直接点任意一章。

<p align="center"><img src="https://cdn.jsdelivr.net/gh/kirie229/picgo-images-hosting@main/mihon-09-mushoku-detail.jpg" alt="无职转生详情页与章节列表" width="360"></p>

阅读器第一次打开会显示左右点击区域。日漫默认从右往左翻：点屏幕左侧下一页，右侧上一页，点中间呼出菜单，可以改翻页方向和阅读模式。条漫改成长条模式，普通漫画用分页就行。

<p align="center"><img src="https://cdn.jsdelivr.net/gh/kirie229/picgo-images-hosting@main/mihon-10-reader.jpg" alt="无职转生阅读器" width="360"></p>

搜不到时换个写法试试：中文名、繁体名、日文罗马字、英文名都可能被不同图源收录。全局搜索搜的是已装插件对应的图源，没装对应插件，搜什么都不会有结果。

## 本地漫画也能看

自己下载好的漫画不用插件也能读。在 Mihon 指定的存储文件夹里建一个 `local` 文件夹，每部作品一个子文件夹，图片或 CBZ 文件放进去，图源页的「本地图源」里就会出现。

## 常见卡点

**装完打开是空的，什么漫画都没有。**

正常。本体不带内容，按第三、四步加商店、装插件。

**插件页一片空白，或者只有「版本过旧」之类的条目。**

多半是加了 Keiyoushi 的 `index.min.json` 旧地址，或者 Mihon 版本太旧。更新到最新稳定版，删掉旧地址，换成第三步的 `index.pb` 地址，再回插件页刷新。

**添加商店失败。**

先查地址是否完整、是否为 HTTPS，再查网络。商店地址指向的是 GitHub 之类的托管服务，网络连不上时加什么都会失败，这不是 Mihon 的问题。

**点安装没反应或被系统拦下。**

「安装未知应用」权限没给 Mihon。去系统设置里给 Mihon 打开这个权限，再回来装。

**同一个插件在列表里出现好几次。**

加了多个商店就会这样，看插件名下面写的所属商店，选一个装就行，不要重复装。

**某个图源打不开、报 403、章节不更新。**

这是图源站点那边的问题，常见原因是站点上了 Cloudflare 验证或者改版了。先更新插件，再换个图源试。Mihon 不托管内容，图源挂了它也变不出章节。

**老 Tachiyomi 用户迁移。**

先在旧 App 里做备份，再在 Mihon 里恢复。注意 v0.21.3 是最后一个支持 Tachiyomi 备份格式和旧版插件的大版本，备份要趁这个版本恢复，拖到下个大版本就恢复不了了。插件本身不在备份里，迁移后要按上面的步骤重新装。

**iPhone 能用吗？**

不能，Mihon 没有 iOS 版，官方也没有计划做。iOS 上我自己用的是 Tachimanga，思路类似，同样要自己加插件。

## 最后

这篇只给三个商店地址，不维护具体图源名单。图源会失效、会改版，名单写出来很快就过期，维护成本太高。某个图源挂了，先更新插件，还不行就换一个图源用。

更细的问题看官方文档：[入门指南](https://mihon.app/docs/guides/getting-started) 和 [插件常见问题](https://mihon.app/docs/faq/browse/extensions)。版本更新记录在[官方更新日志](https://mihon.app/changelogs/)。
