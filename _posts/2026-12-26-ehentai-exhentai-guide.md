---
layout: post
title: E绅士里站访问教程：从注册账号到进入里站
categories: guides
---

> 文章出处：[NiceBowl的博客](https://nicebowl.fun/11)
>
> 原作者：NiceBowl
>
> 本文为整理版，保留原教程的核心步骤与结论，删去了致谢及之后的内容。细节以原文为准。

## 一、表站和里站有什么区别

E-Hentai（表站）是同人本资源站，资源量大、标签体系细，NON-H 分区也有不少值得收藏的非成人内容。ExHentai（里站）是同一体系下的隐藏站点，收录范围比表站更广，部分在表站检索不到的作品只能在里站找到，页面内也没有广告。

进入里站需要账号权限，不是注册完就能直接进，下面按顺序说明。

## 二、注册账号

注册前先注意三件事，这三点直接影响账号能不能拿到里站权限：

- 网络位置尽量选欧美地区节点，亚洲地区 IP 注册的账号大概率拿不到权限，公共节点因为多人共用、可能已被人注册过，风险更高。
- 邮箱不要用 QQ、163、126、新浪等国内邮箱，优先用 Gmail 一类海外邮箱。
- 浏览器语言和环境尽量保持英文。

注册流程本身不复杂：打开[表站](https://e-hentai.org)，点页面上方的 My Home。

![表站首页 My Home](https://nicebowl.fun/usr/uploads/2020/01/3439819321.png)

再点 Register 注册新用户，同意条款后填写用户信息。

![注册入口](https://nicebowl.fun/usr/uploads/2020/01/3399346305.png)

填写时要分清两个名字：**log in username** 是登录时用的用户名，**display name** 是评论时对外显示的昵称，别填混。

![填写用户信息](https://nicebowl.fun/usr/uploads/2020/01/2534526940.png)

提交后回到登录页，用 log in username 登录，再回表站 My Home，能正常显示个人页面就说明注册成功。

![注册成功后的个人页面](https://nicebowl.fun/usr/uploads/2020/01/1585637208.png)

## 三、等待审核

新账号要经过后台审核才有里站权限，审核通过不会发邮件通知，只能自己去试。原文作者的账号大约一周通过，也有读者等了近一个月，常见区间是 10 到 20 天。超过一个月还进不去，多半是注册环节出了问题，比如邮箱或 IP 不合格，建议换条件重新注册，不要死等。

## 四、测试里站权限

这是最容易翻车的一步。访问[里站](https://exhentai.org)出现下面这种白屏，只有两个原因：账号还没权限，或者当前 IP 不合格。

![里站白屏界面](https://nicebowl.fun/usr/uploads/2020/08/1208452909.png)更麻烦的是，每次访问失败，里站都会在浏览器里留下一条失败的 Cookie 记录，之后哪怕条件对了也会继续白屏。所以测试前必须先清掉里站的站点数据。

正确顺序是三步，原文叫它「访问里站三板斧」：

1. 退出登录，清除浏览器里 exhentai.org 的 Cookie 和站点数据，删不明白就直接清全部浏览数据。

![清除里站站点数据](https://nicebowl.fun/usr/uploads/2020/01/578707704.png)
2. 开欧美地区节点，登录表站，确认登录状态正常。
3. 新开标签页访问里站。能打开下面这个界面就是权限已到，白屏就是还没通过，过几天重复这三步再试。

![成功进入里站](https://nicebowl.fun/usr/uploads/2020/02/610802217.png)

整个访问流程可以看原文这张流程图：

![访问里站流程图](https://nicebowl.fun/usr/uploads/2021/01/1387982374.png)

测试时同样要用欧美 IP，大陆和部分香港 IP 即使账号有权限，账密登录也会白屏。

成功进入后，里站会生成一组与账号绑定的 Cookie（igneous、ipb_member_id、ipb_pass_hash 三项），可以在浏览器开发者工具的存储面板里查看。把这组 Cookie 保存下来，换设备或用第三方应用时写入，就能绕过 IP 校验直接进入。反过来，失败时生成的 igneous 是 null 或 mystery，看到这个值就说明这次访问被判定为非法，先清 Cookie 再重试。

另外提醒一句，cookie 会过期，账号密码不会。没有特殊需求，老老实实账密登录最稳。

## 五、图片配额与 509 警告

E-Hentai 给每个 IP 一份图片配额，浏览和下载都会消耗，耗尽就会触发 509 警告，配额随时间慢慢恢复。多人共用同一个节点 IP 时，配额被一群人瓜分，最容易触发 509，换节点或换质量好一点的服务能缓解。

也可以向站点捐赠成为会员，最低 20 美元，用比特币或比特现金支付。会员按账号单独计算配额，不再和别人抢，还能在表站直接看里站作品并屏蔽广告，但捐赠本身不等于获得里站权限，这一点要分清。

## 六、第三方阅览器

- **EhViewer**（Android）：老牌非官方应用，原作者 Hippo 的公开版停在 1.7.3，后续有多个社区维护版本，如 [SXJ 版](https://github.com/xiaojieonly/Ehviewer_CN_SXJ)、[Overhauled 版](https://github.com/Ehviewer-Overhauled/Ehviewer)、[xb2016 版](https://github.com/xb2016/EhViewer-NekoInverter)，大多修复了评论、缩略图和翻页问题。NekoInverter 版已停止维护。
- **EhPanda**（iOS / iPadOS）：[官网](https://ehpanda.app)，开源，设计简洁，功能相对少一些。
- **FEhViewer**：[Flutter 跨平台版](https://github.com/honjow/FEhViewer)，支持 Android、iOS、Windows、macOS。
- **JHenTai**：[跨平台版](https://github.com/jiangtian616/JHenTai)，支持 Android、iOS、Windows、macOS、Linux。

这些应用的问题请去各自项目区反馈，原文作者不负责维护。

## 七、重点总结

- 注册和测试都用欧美 IP，邮箱避开国内邮箱。
- 分清 log in username 和 display name。
- 验证码反复过不去，通常是节点质量问题，换一个再试。
- 网址逐字核对，https 不要敲成 http。
- 用 EhViewer 账密登录时也要开代理，理由和测试权限一样。
- 访问里站记住三板斧：清数据、欧美节点登录表站、再进里站。
- 账号不要多人共用，不要用下载机器人和爬虫，权限有被收回的可能。
- 遇到问题先在原文评论区用 Ctrl+F 搜，常见问题大多有人答过。

## 出处

本文整理自 NiceBowl 的《E绅士里站访问教程——从注册账号到进入里站》，原文地址：[https://nicebowl.fun/11](https://nicebowl.fun/11)。原作者：NiceBowl。
