# Knowledge Debt · 知识欠账

和 AI 一起把东西做出来以后，我想给自己留一道题。

> 如果明天再遇到同一个问题，我能独立解释原因、预测结果，再动手验证吗？

这个仓库收集那些「已经用上了，却还没完全理解」的知识。每个专题都从一次真实的协作经历开始，留下当时的问题、能复现的小实验和下一次自测的标准。

[打开网络研习室](https://network-study-lab.noble-wood-9336.chatgpt.site/) · [查看知识清单](notes/README.md) · [记录一个新问题](https://github.com/LYnini752/knowledge-debt/issues/new?template=knowledge-gap.md)

## 01　计算机网络

让 AI 帮忙搭好一个运动分析网站后，浏览器里出现了 `http://127.0.0.1:7874/`。电脑能打开，为什么把同一个地址发到手机上就不行？如果电脑只有一个网口，它又是怎么同时提供多个服务的？

这两个问题带出了第一个专题。**网络研习室**包含 15 讲、60 个图解步骤、3 个交互实验和 30 道带解析的练习题。

[![网络研习室第一讲，数据怎样经过处理器、内存、网卡和网线](assets/networking.png)](https://network-study-lab.noble-wood-9336.chatgpt.site/)

| 我想弄明白的事 | 从这里试 |
| --- | --- |
| 网线插口、网络接口、TCP 端口分别在哪里？ | [第 2 讲 · 网卡与网络接口](https://network-study-lab.noble-wood-9336.chatgpt.site/#course/2) |
| 手机和电脑连了同一个 Wi-Fi，为什么还是打不开？ | [实验 · 改变连接目标和监听地址](https://network-study-lab.noble-wood-9336.chatgpt.site/#lab/1) |
| 只改子网掩码，两台设备的网络归属会变吗？ | [实验 · 比较两个 IP](https://network-study-lab.noble-wood-9336.chatgpt.site/#lab/2) |
| HTTP 路径、TCP 端口和 IP 地址分别写进哪里？ | [实验 · 逐层拆开请求](https://network-study-lab.noble-wood-9336.chatgpt.site/#lab/3) |
| 为什么关掉个人电脑，公网网站依然可以使用？ | [第 15 讲 · 部署与反向代理](https://network-study-lab.noble-wood-9336.chatgpt.site/#course/15) |

## 怎样记下一笔知识欠账

1. **抓住疑问**　用 [Issue 模板](.github/ISSUE_TEMPLATE/knowledge-gap.md) 留下触发问题的操作和当时的判断，删去密钥、个人数据与内部业务信息。
2. **先预测，再验证**　只改变一个条件，比较实际结果和原来的猜测。可以照着 [回环地址的实验记录](notes/loopback.md) 写。
3. **换个场景再试**　合上答案，向别人讲清楚原理，在另一组条件下做出正确预测。把证据补进 [知识清单](notes/README.md)，再关闭 Issue。

## 在自己的电脑上运行

下载仓库后，直接用浏览器打开 [docs/index.html](docs/index.html) 即可离线学习，不需要安装依赖。也可以在仓库根目录运行本地服务器。

```sh
python3 -m http.server 7897 --bind 127.0.0.1 --directory docs
```

访问 [本机网站](http://127.0.0.1:7897/)，在终端按 Control + C 停止服务。浏览器按访问地址分别保存答题进度和笔记；从「我的笔记」可导出 Markdown。个人学习记录不会随源码提交。

## 更新课程

课程原稿在 [src/networking/lessons.js](src/networking/lessons.js)，界面和交互也在同一目录。用 Node.js 18 或更高版本执行下列命令，无需安装第三方包。

```sh
node scripts/build.mjs
node scripts/build.mjs --check
```

第一条命令将课程、图解和交互合并为单文件网页。第二条命令检查课程结构、答案格式、脚本语法，以及网页是否与源码一致。提交时保留生成的 `docs/index.html`，这样下载后即可使用。

当前公网版由独立的静态托管服务提供。GitHub 保存项目源码和可运行副本，提交到仓库不会自动更新现有公网地址。
