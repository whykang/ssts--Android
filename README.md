## 随身听书 iOS 版现已上架 App Store

**支持中国大陆及其他地区的 App Store，欢迎下载体验！**

**App Store 上架版不支持插件。如需使用插件，请下载下方的 iOS IPA 安装包，自行签名后安装。**

在 App Store 搜索「随身听书」，或扫描下方二维码下载。也可以[点击这里直接前往 App Store](https://apps.apple.com/cn/app/随身听书/id6833734340)。

<a href="https://apps.apple.com/cn/app/随身听书/id6833734340">
  <img src="assets/appstore-qrcode.png" alt="扫描二维码下载随身听书 iOS 版" width="220">
</a>

---

## 关于后续插件分享的说明

目前安卓版和 iOS 版以及电脑版均已支持 MCP，通过 WorkBuddy、DeepSeek Harness、Codex 等 AI 工具连接应用，基本只需一句话，就能让 AI 协助制作、调试和安装插件。例如：

> 连接 MCP：`http://设备IP:8765/mcp`，帮我制作 `https://网站地址` 的听书源，测试通过后安装到应用中。

**鼓励大家根据自己的需求制作插件源，供自己学习和使用。**

为避免潜在的版权风险，**后续可能不再提供插件合集或下载链接**，应用本身仍将继续更新和维护。

---

# 随身听书（安卓和ios版）

一个聚合听书工具。程序本身只是播放器，不带任何内容：听书源来自用户导入的**插件**，也可以听自己网盘和手机里的音频。

## 下载（6.0）

- **安卓版 6.0**（Android 7.0 及以上）：[ssts-v6.0.apk](https://github.com/whykang/ssts--Android/releases/download/v6.0/ssts-v6.0.apk)
- **iOS 插件版 6.0**（iOS 15 及以上，未签名，需自行签名安装）：[ssts-ios-6.0-unsigned.ipa](https://github.com/whykang/ssts--Android/releases/download/v6.0/ssts-ios-6.0-unsigned.ipa)
- **ebook 电子书插件合集**（9 个书源供参考）：[ebook.zip](https://gitee.com/whykan/ssxz/raw/master/ebook.zip)
- **听书插件包 5.7**：[Sources-v5.7.zip](https://github.com/whykang/ssts--Android/releases/download/v5.7/Sources-v5.7.zip)
- 完整更新说明：[6.0 Release](https://github.com/whykang/ssts--Android/releases/tag/v6.0) · 历史版本：[Releases](https://github.com/whykang/ssts--Android/releases)

在“插件”页选择“从网址导入”，粘贴对应的直链即可；也可下载 ZIP 后从文件导入。

**ebook 电子书插件直链：**

```text
https://gitee.com/whykan/ssxz/raw/master/ebook.zip
```

**听书插件包直链：**

```text
https://gitee.com/whykan/ssxz/raw/master/Sources-v5.7.zip
```

## 最新更新（6.0）

- 新增**网盘支持显示电子书**，并增加**电子书插件支持**，提供 9 个电子书书源供参考。
- 新增**单曲循环 / 列表循环**切换，每本书独立记忆，默认顺序播放，并支持云同步。
- 新增**详细听书统计页面**，支持按书排行、24 小时时段、星期分布、连续打卡与 12 周热力图，并修复热力图星期标签对齐。
- 新增**首次预缓存延迟**设置，默认播放满 2 分钟后开始；试听选书时不立刻下载，也不误删旧缓存。
- 新增**外部打开 / 导入单本电子书**，支持 TXT / EPUB / PDF / MOBI / AZW3 / AZW。
- 新增**书架书籍信息编辑**功能，支持编辑书名、作者和演播。
- 修复**本地音频与网盘章节排序错乱**，支持中文数字、全角数字、上 / 中 / 下分集、去后缀与忽略大小写。
- 修复**插件版 iOS 本地文件夹无法选择**的问题。
- 修复**“已下载”列表不同步书架最新封面**的问题。
- 修复**定时按集关闭**播完重开后仍从上一集重播的 Bug。
- 修复**Android 13 无封面时通知栏播放器背景发白**的问题。
- 优化**倍速滑块与刻度对齐**，修复**安卓书签 / 已下载页居中错位**的问题。

## 界面预览

| 书架 | 发现 | 播放 | 插件 |
|:---:|:---:|:---:|:---:|
| ![书架](docs/images/library.jpg) | ![发现](docs/images/discover.jpg) | ![播放](docs/images/player.jpg) | ![插件](docs/images/plugins.jpg) |

## 功能

**听书源**

- **插件**：从文件或网址导入 zip 插件包，一个插件可以包含多个源；支持启用、禁用、排序、删除，源的登录和设置，一键测试和调试日志
- **网盘**：内置夸克网盘、百度网盘、阿里云盘、115 网盘和 WebDAV，在设置里开启并登录自己的账号后使用；每个文件夹是一本书，里面的音频是章节，可以指定只看某个目录
- **本地文件**：在设置里选择手机上的一个文件夹，第一层文件夹是分类，里面的文件夹是一本本书；没有封面图时会按书名自动找封面
- **电子书朗读**：支持本地、网盘和插件电子书，可外部打开或导入 TXT / EPUB / PDF / MOBI / AZW3 / AZW，支持选择朗读引擎、声音和语速
- **广播电台**：插件里有“云听”的全国电台直播和回听、“全球电台”与“听听 FM”；也可以在设置里添加自己的电台

**找书**

- **发现**：按源浏览分类，一键切换听书源，滚动到底自动加载下一页，封面网格 / 列表两种显示
- **聚合搜索**：多个源同时搜索，结果按源筛选；需要人机验证的源可以在应用内完成验证
- **书架**：收藏的书和最近播放，记住每本书及每一集的播放位置，支持分类与连载 / 完本状态
- **云同步**：通过坚果云（WebDAV）在安卓、iOS、Mac 之间同步书架、播放记录、每集进度、书签和手动封面；可选同步插件及删除记录，默认关闭

**播放**

- 后台播放，通知栏 / 锁屏 / 耳机控制
- 每集独立断点续播；自动续播下一集从头开始，手动选集恢复进度；目录显示收听状态
- 倍速 0.5x – 3x、音量 0 – 500%，每本书记住自己的倍速和音量；可以跳过静音
- 下载到本机离线听，可以按区间下载；播放时自动预缓存后面几集
- 详细听书统计：按书排行、24 小时时段、星期分布、连续打卡与 12 周热力图
- 书签：记下某一集的某个位置，可以写备注
- 快进快退（步长可调）
- 定时关闭：本集结束后、播完几集、预设时长或自定义分钟数，结束前音量渐弱，摇一摇重新计时
- 顺序播放、单曲循环、列表循环，每本书独立记忆并支持云同步
- 单书跳过片头片尾
- 章节倒序、按标题筛选、定位到上次听到的位置

**界面**

- 浅色、深色、跟随系统
- 7 种主题色

## 插件

这个仓库放的是插件相关的部分：开发文档、示例插件的源码和打好的插件包。

- 📦 [Sources-v5.7.zip](https://github.com/whykang/ssts--Android/releases/download/v5.7/Sources-v5.7.zip)：打好的插件包（5.7），下载后在 App 的“插件”页点 `+` →“从文件导入 zip”

- 📖 [插件开发指南](docs/plugin-development.md)：插件包结构、源的写法、宿主提供的能力、调试和打包
- 🧩 [plugins/ShunSources](plugins/ShunSources)：示例插件的源码，覆盖了文档里提到的大部分写法

插件是一个 zip，里面放一个 `manifest.json` 和若干 JavaScript 脚本，脚本里用 `registerSource({...})` 注册源：

```js
registerSource({
  id: '0f9c0b5c2d7e4c1b9a0e6f3a2b1c4d5e',
  name: '我的站点',
  url: 'https://example.com',

  search: function (keywords, page) {
    var doc = this.host.getHtml('https://example.com/search?q=' + encodeURIComponent(keywords) + '&p=' + page);
    var books = doc.select('.item').map(function (e) {
      return { coverUrl: e.first('img').absUrl('src'), bookUrl: e.first('a').absUrl('href'), title: e.first('h3').text() };
    });
    return { books: books, totalPage: page };
  },

  bookDetail: function (bookUrl) {
    var doc = this.host.getHtml(bookUrl);
    return { episodes: doc.select('#playlist a').map(function (a) { return { title: a.text(), url: a.absUrl('href') }; }) };
  },

  audio: function (episodeUrl) {
    return this.host.getHtml(episodeUrl).first('audio').absUrl('src');
  }
});
```

完整说明见[插件开发指南](docs/plugin-development.md)。

## 说明

本程序只是播放器，不提供任何内容，所有音频都来自插件访问的第三方网站或用户自己的网盘和文件，请支持正版。
插件脚本会在本机访问网络，请只导入你信任的来源提供的插件。

