# wiki-view

[English](#english) | [简体中文](#简体中文) | [详细使用说明](docs/README.md)

![wiki view 全景：35 页知识库实时在线](docs/1.png)

![小库与断线重连指示灯](docs/view.png)

## English

A zero-runtime-dependency browser preview for any markdown note directory.
**Two note formats are supported natively: Obsidian-style `[[wikilink]]` vaults
AND OpenWiki-generated wikis (relative markdown links)** — both grammars become
graph edges, and mixing them is fine. Point it at a folder of `.md` files and get a force-directed knowledge graph
with particle glow, live reload on file changes, a readable page pane, mermaid
diagrams, search/type filtering and light/dark themes.

```bash
npm i -g wiki-view
wiki-view                 # preview the current directory as a note vault
wiki-view ~/brain         # preview any directory
wiki-view ./openwiki      # an OpenWiki-generated wiki is just a directory
wiki-view --port 4400 --no-open
```

Links become edges in two grammars: relative markdown links (`[x](foo.md)`)
and Obsidian-style wikilinks (`[[page]]`, `[[page#anchor]]`, `[[page|alias]]`).
YAML frontmatter (`title`, `type`, `tags`, `description`) feeds node metadata.
The server is plain Node built-ins; the browser loads four pinned CDN libraries
(force-graph, marked, dompurify, mermaid) with SRI hashes.

## 简体中文

零运行时依赖的 markdown 笔记目录浏览器预览。**原生支持两种笔记格式：Obsidian 式
`[[wikilink]]` 库，以及 OpenWiki 生成的 wiki（相对 markdown 链接）**——两种链接
语法都成边，混用互不干扰；OpenWiki 用户直接 `wiki-view ./openwiki`，无需转换。
指向任意 `.md` 文件夹，得到
力导向知识图谱（粒子光晕）、文件改动实时刷新、可读页面栏、mermaid 图、
搜索/类型过滤、明暗主题。

```bash
npm i -g wiki-view
wiki-view                 # 把当前目录当笔记仓库预览
wiki-view ~/brain         # 预览任意目录
wiki-view ./openwiki      # OpenWiki 产物也只是一个目录
wiki-view --port 4400 --no-open
```

两种链接语法都成边：相对 md 链接与 Obsidian 式 `[[wikilink]]`（含锚点/别名）。
YAML frontmatter 提供节点元数据。服务端纯 Node 内置模块；浏览器端四个锁版本
CDN 库带 SRI 校验。

## 致谢 / Credits

The graph and reader core descend from the OpenWiki authors' visualizer and the
early community port; this project maintains, trims and extends it independently
(wikilink grammar, cwd-default vault, branding and docs). Thanks to the original
authors and community contributors for the foundation.

预览器主体源自 OpenWiki 原作者的 visualizer 与早期社区 port；本项目独立维护、
精简与扩展。感谢原作者与社区贡献者奠定的底子。