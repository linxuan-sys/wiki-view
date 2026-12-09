# wiki-view 使用说明

[返回项目主页](../README.md)

> **重点：两种笔记格式都支持。** 不只是 Obsidian 的 `[[wikilink]]` _vault_，
> **OpenWiki 生成的 wiki（相对 markdown 链接）同样原生支持**——两种链接语法
> 都解析成图谱的边，混用也互不干扰。OpenWiki 用户直接 `wiki-view ./openwiki`
> 即可，无需任何转换。

wiki-view 是一个**零运行时依赖**的 markdown 笔记目录浏览器预览器：把任意一文件夹
`.md` 变成力导向知识图谱 + 可读页面栏，文件改动实时重画。服务端只用 Node 内置模块，
浏览器端四个锁版本 CDN 库（force-graph / marked / dompurify / mermaid，带 SRI 校验）。
不装 agent、不建数据库、不写配置目录——指哪看哪。

![wiki view 全景：35 页知识库实时在线](1.png)

*上图：一个 35 页的中文知识库。左栏按类型分组列页，中间力导向球（节点大小=连接度，
颜色=类型），右栏渲染选中页全文；右上角 LIVE 灯表示文件监听在线。*

![小库与断线指示](view.png)

*上图：9 页小库。右上 RECONNECTING 灯=浏览器与服务端的 SSE 连接断开正在重连
（服务重启或休眠唤醒时会出现），重连成功自动回 LIVE 并刷新图谱。*

## 安装与命令

```bash
npm i -g wiki-view        # 或 pnpm add -g wiki-view
wiki-view                 # 把【当前目录】当笔记仓库打开
wiki-view ~/brain         # 打开指定目录
wiki-view ./openwiki      # OpenWiki 生成的 wiki 也只是一个目录，直接指过去
wiki-view --port 4400     # 指定首选端口（被占用自动 +1 递增）
wiki-view --no-open       # 不自动开浏览器（CI / 远程场景）
wiki-view -h              # 帮助
```

默认浏览器打开 `http://127.0.0.1:4321`。只监听本机回环，不对外网暴露。
目录不存在或不是目录会直接报错退出，不会凭空建目录。

## 界面分区

- **顶栏**：品牌字、当前仓库名与页数、LIVE/RECONNECTING 状态灯、隐藏图谱按钮（⛶）、
  明暗主题切换（◐）。
- **左栏 PAGES**：搜索框 + 类型下拉过滤；列表按 frontmatter 的 `type` 分组着色，
  点击跳页；过滤同时作用于列表与球（不匹配的节点淡出）。
- **中栏图谱**：force-graph 力导向布局，节点带粒子光晕；拖拽节点/平移/滚轮缩放；
  悬停高亮邻边；点击节点在右栏开页。
- **右栏阅读**：渲染选中页 markdown——标题、表格、代码块、mermaid 围栏图；
  页内链接可点击跳页（见下节两种语法）。

## 链接即边：两种语法都认

1. **相对 markdown 链接**：`[文字](foo.md)`、`[文字](../bar.md#锚点)`。
   按文件相对路径解析，URL 编码自动解码。
2. **Obsidian 式 wikilink**：`[[页名]]`、`[[页名#锚点]]`、`[[页名|别名]]`。
   按 basename 全库匹配、大小写不敏感；`![[嵌入]]` 不算页引用被跳过；
   带路径的 `[[dir/页]]` 会回退到 basename 再试。

解析到的目标若存在就成边（双向记录 links/backlinks，去重、去自环）；
阅读栏里 wikilink 会被翻译成相对 md 链接复用现成跳转管线，**悬空目标留纯文本**不装死。
已知限制：basename 重名时取扫描到的第一个（与 Obsidian 行为一致）。

所以 OpenWiki 产物（md 链接）与 Obsidian _vault_（wikilink）都能直接成球；
混用两种语法也互不干扰。

## 节点元数据：YAML frontmatter

每页开头可选一段 frontmatter，支持标量、行内数组与短横列表：

```yaml
---
title: 页面标题
type: concept
tags: [a, b]
description: 一句话摘要
---
```

`title` 缺省回退正文第一个标题或文件名；`type` 决定分组与配色；`tags`/`description`
进搜索与悬停提示。没有 frontmatter 的裸 md 也能看，只是全归默认类型。

## 实时刷新原理

服务端 `fs.watch` 盯目录 → 重建图谱 JSON → 通过 **SSE**（`/events`）推 `reload` 事件
→ 浏览器重拉 `/api/graph` 重画球，阅读栏若开着同一页也同步刷新。
改文件、加文件、删文件都秒级可见；连接断开时顶栏变 RECONNECTING 并自动重试。

## 安全与依赖面

- 服务端：纯 Node 内置（http/fs/path/crypto），**零 npm 运行时依赖**；只绑 127.0.0.1。
- 浏览器：四个 CDN 库锁精确版本 + SRI 哈希；页面 CSP 限制脚本来源。
- 渲染：marked 解析后先过 DOMPurify 再 innerHTML，剥脚本/事件handler/危险协议。
- 不上传任何内容：所有解析与渲染发生在本机与本浏览器。

## 开发与编译

```bash
pnpm install          # 仅开发依赖：typescript + @types/node
pnpm run build        # tsc 两份（服务端/浏览器）+ 拷贝 styles.css 进 dist
node dist/cli.js .    # 不装全局直接跑
```

`tsconfig` 开 `noUnusedLocals` / `noUnusedParameters`，死变量编译不过。
发布包只带 `dist/`、`README.md`、`LICENSE` 与 `docs/`，源码与开发依赖不进包。

## 常见问题

- **球全是孤岛？** 页间没有链接。两种语法任一写上即成边；Obsidian 用户可跑
  cross-linker 之类工具补链。
- **端口被占？** 自动递增找空位，横幅会打印实际 URL；也可 `--port` 指定。
- **非 git 目录能用吗？** 能。git 与否无关，只扫 md 文件。
- **中文文件名/空格路径？** 支持；wikilink 与 md 链接均按 UTF-8 解析。
- **能看 PDF/图片吗？** 不能。只吃 markdown 文本；图片可作为 md 内嵌资源显示，
  但不会成为图谱节点。

## 致谢

预览器的图谱与阅读栏主体源自 OpenWiki 原作者的 visualizer 设计，社区 port 亦贡献了
早期形态；本项目在其基础上独立维护、精简与扩展（wikilink 语法、默认当前目录、
品牌与文档）。感谢原作者与社区贡献者奠定的底子。