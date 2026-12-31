<p><a href="https://github.com/VoltAgent/voltagent/pull/1648"><img src="fix.svg" width="816" alt="修复前注释里的旧内容进了索引，修复后只剩 Before and after"></a></p>

# VoltAgent：网页注释不再混进知识库

[English](README.en.md) · [上游仓库](https://github.com/VoltAgent/voltagent) · [上游说明](../README.md) · [PR #1648](https://github.com/VoltAgent/voltagent/pull/1648)

> VoltAgent is a TypeScript framework for building AI agents. This is my fork, kept for one fix: when a web page was split up for a knowledge base, old text hidden in its comments was indexed too.

VoltAgent 是用 TypeScript 搭建 AI Agent 的框架。这是我的分支，只为修一个问题：把网页切成小段放进知识库时，注释里藏着的旧内容也被一起收了进去。

- **上游状态**：[#1648](https://github.com/VoltAgent/voltagent/pull/1648) 已提交，自动检查通过，等维护者查看（2026-12-31）
- **改了哪里**：[`html-chunker.ts`](../packages/rag/src/chunkers/html-chunker.ts)，另加 5 项测试 · [看差异](https://github.com/VoltAgent/voltagent/pull/1648/files)
- **影响**：用 `HtmlChunker` 处理网页的知识库。注释里的文字用户看不见，AI 却会当成正文引用
- **测试**：知识库模块的 52 项测试全部通过

## 为什么会出错

原来的代码遇到 `<` 就删到下一个 `>` 为止。注释里如果还有标签，碰到第一个 `>` 就停了，后面的文字和 `-->` 都留了下来。

## 修复前后

```html
<p>Before<!-- <strong>Old instructions</strong> --> and after</p>
```

| 修复前 | 修复后 |
| :-- | :-- |
| `BeforeOld instructions --> and after` | `Before and after` |

## 怎么改的

按出现的先后顺序，把注释、脚本、样式和标签一次处理完。先遇到注释就整段跳过，先遇到脚本就整段跳过，互不干扰。

测试覆盖了几种容易出错的写法：跨行的注释、用 `--!>` 结尾的注释、注释里的 `<script>`，还有属性和脚本里碰巧出现的 `<!--`。

## 自己试一下

需要 Node.js 20 或更高版本。这样只安装和测试这次修复涉及的部分，不会装上整个仓库的依赖。

```sh
git clone --depth 1 https://github.com/SteinsGatee/voltagent
cd voltagent/packages/rag
npm install --workspaces=false --no-package-lock
npx vitest run html-chunker
```

## 这个仓库的分支

| 分支 | 内容 |
| :-- | :-- |
| `akuya` | 修复加上这页说明，默认显示 |
| `fix-rag-html-comments` | 提交给上游的版本 |
| `main` | 上游原版 |

## 我给其他项目的修复

| 项目 | 修复 |
| :-- | :-- |
| [tqdm](https://github.com/SteinsGatee/tqdm) | 用 `--write-bytes` 输出字节时，进度条不再报错 |
| [dayjs](https://github.com/SteinsGatee/dayjs) | 严格模式判为无效的日期，换算后仍然无效 |
| [ChatDev](https://github.com/SteinsGatee/ChatDev) | 对话保存再读取，工具调用的附加信息不再丢失 |
| [langchainjs](https://github.com/SteinsGatee/langchainjs) | 固定长度的列表，流式输出时不再提前报错 |
| [Leaflet](https://github.com/SteinsGatee/Leaflet) | 拖动地图后，标签不再伸到画面外 |

代码版权归 [VoltAgent/voltagent](https://github.com/VoltAgent/voltagent) 的作者所有，按[原许可证](../LICENCE)发布。更多我做的东西在[我的主页](https://github.com/SteinsGatee)。
