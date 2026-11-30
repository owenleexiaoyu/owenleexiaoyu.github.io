---
{"dg-publish":true,"permalink":"/Inbox/261118 关于 MemoApp 的想法/","tags":["想法"],"noteIcon":"","created":"2026-11-18","updated":"2026-11-19T09:53:07.970+08:00","dg-note-properties":{"date":"2026-11-18","tags":["想法"]}}
---

我想在 [https://github.com/ldlywt/IdeaMemo](https://github.com/ldlywt/IdeaMemo)  这个项目的基础上，后端结合 [https://github.com/usememos/memos](https://github.com/usememos/memos) 项目，做一个收集日常灵感、剪藏的 App，它会结合稍后读和链接搜集软件比如 cubox，以及随手记软件比如 flomo。

我的设想是，我把一些链接粘贴到 memos 里，发一条帖子，它会自动去解析内容，需要支持的平台至少需要包含小红书、bilibili、youtube、x。这点上 Snippo 这个软件的效果挺不错，能使用 REA 来逆向它吗？看看它是怎么实现的。然后我也可以记录一些自己平时的灵感。我的设想是，使用 ideamemo 作为输入的 app，但是改造它，和 memos 的数据格式、功能做一定对齐，自部署 memos，在 ideamemo 里输入后，直接通过 API 传到 memos 的数据库里，然后可以在网页里查看，网页里也可以输入，也会同步到 app 端。未来甚至可以做一个 Obsidian 插件，将 memos 里的帖子定期往 Obsidian 里同步。你再给我整理下需求