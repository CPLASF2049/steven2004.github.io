<div align="center">
  <a href="https://cplasf2049.github.io/steven2004.github.io/">
    <img width="100%" src="docs/images/home.jpg" alt="Steven's Blog 首页">
  </a>
</div>

<p align="center">
  <a href="https://cplasf2049.github.io/steven2004.github.io/"><img src="https://img.shields.io/badge/WEBSITE-LIVE-196c58?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="https://github.com/CPLASF2049/steven2004.github.io"><img src="https://img.shields.io/badge/SOURCE-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source"></a>
  <a href="https://cplasf2049.github.io/steven2004.github.io/atom.xml"><img src="https://img.shields.io/badge/RSS-SUBSCRIBE-FFA500?style=for-the-badge&logo=rss&logoColor=white" alt="RSS"></a>
  <a href="mailto:hust_steven2004@163.com"><img src="https://img.shields.io/badge/EMAIL-CONTACT-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Hexo-8.1.2-0E83CD?style=flat-square&logo=hexo&logoColor=white" alt="Hexo">
  <img src="https://img.shields.io/badge/Fluid-1.9.9-196c58?style=flat-square" alt="Fluid">
  <img src="https://img.shields.io/badge/KaTeX-Math-0B7285?style=flat-square" alt="KaTeX">
  <img src="https://img.shields.io/badge/GitHub%20Pages-Static-20332f?style=flat-square&logo=github&logoColor=white" alt="GitHub Pages">
  <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh"><img src="https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-4C8C6F?style=flat-square" alt="License"></a>
</p>

<h1 align="center">Steven's Blog</h1>

<p align="center">
  <strong>记录计算机学习，探索技术，也珍藏生活。</strong><br>
  一个持续更新的个人技术博客与数字花园
</p>

**Steven's Blog** 是一个围绕计算机学习、AI Agent、量子计算、软件工程与生活记录的个人博客。这里既有成体系的课程与项目笔记，也收藏那些值得记住的日常。

全站以 Markdown 写作，由 Hexo 静态生成，托管在 GitHub Pages。没有服务器，没有数据库——只有持续更新的文字，以及一套认真打磨过的阅读界面。

## 核心体验

- **沉浸式首页** — 全屏头图、逐字出现的站点标题、30 首带作者与出处的古典诗词轮播，以及暂停与换句控制。
- **编辑感内容体系** — 最新文章推荐、单列文章卡片、年份归档时间线、主题分类卡片、标签索引与个人档案页，统一在同一套深青色玻璃拟态视觉里。
- **专注的阅读体验** — KaTeX 数学公式、代码高亮、桌面侧边目录与手机折叠目录、阅读时长、上一篇 / 下一篇导航。
- **探索与发现** — 全站本地搜索、跟随系统的暗色模式、RSS 与 Sitemap，并按分类和标签组织内容。
- **双端友好** — 桌面、平板与手机响应式布局；封面按比例占位、原生图片懒加载、移动端动画降级，并尊重系统的「减少动态效果」设置。
- **纯静态交付** — Markdown → Hexo → GitHub Pages，一次构建即可发布，无服务器与数据库依赖。

## 界面预览

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/article.jpg" width="100%" alt="文章页">
      <sub>文章页 · 封面、目录与正文排版</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/archives.jpg" width="100%" alt="归档页">
      <sub>归档 · 沿时间线回顾文章</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/categories.jpg" width="100%" alt="分类页">
      <sub>分类 · 按主题发现内容</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/mobile.jpg" width="44%" alt="移动端">
      <sub>移动端 · 折叠目录与阅读排版</sub>
    </td>
  </tr>
</table>

## 系统架构

```mermaid
flowchart LR
    A["Markdown 文章<br/>source/_posts"] --> B["Hexo 8<br/>静态构建"]
    B --> C["Fluid + 站点自有模板<br/>页面与交互"]
    C --> D["public/<br/>HTML · CSS · JS · 图片"]
    D --> E["gh-pages 分支"]
    E --> F["GitHub Pages"]
    F --> G["桌面 / 手机 / RSS / 搜索"]
```

归档、分类、标签、本地搜索索引、RSS 与 Sitemap 都在构建阶段生成；`main` 分支保留源码，`gh-pages` 分支只存放可以公开访问的静态产物。

## 技术规格

| 类型 | 规格 |
| --- | --- |
| 站点框架 | Hexo 8.1.2 |
| 主题 | Fluid 1.9.9（使用站点自有的 EJS 模板覆盖） |
| 写作格式 | Markdown + YAML Front Matter |
| 数学公式 | `markdown-it` + KaTeX，构建时渲染为 HTML |
| 搜索 | 构建时生成 `local-search.xml` 本地索引 |
| 主题模式 | 浅色 / 深色 / 跟随系统 |
| 部署 | `main` 源码 → `gh-pages` 静态产物 → GitHub Pages |
| 运行形态 | 纯静态，无服务器、无数据库 |

## 快速开始

**环境要求：** Node.js ≥ 20.19

```bash
git clone https://github.com/CPLASF2049/steven2004.github.io.git
cd steven2004.github.io
npm install
npx hexo server
```

本地预览地址：<http://localhost:4000/steven2004.github.io/>

构建并发布站点：

```bash
npx hexo clean
npx hexo generate    # 生成 public/
npx hexo deploy      # 推送到 gh-pages
```

Windows 下（PowerShell）也可以使用仓库自带的快捷命令：

```powershell
.\blog.cmd preview
.\blog.cmd new "文章标题" my-post
.\blog.cmd publish "post: 新文章"
```

`blog.cmd publish` 会先发布站点，再提交并推送源码；单独执行 `npx hexo deploy` 只更新 `gh-pages`。

## 写一篇新文章

```bash
npx hexo new post "我的新笔记" --slug my-post
```

文章会生成在 `source/_posts/my-post.md`，使用 Front Matter 描述元数据：

```yaml
---
title: 我的新笔记
date: 2026-12-21 14:00:00
categories:
  - 学习笔记
tags:
  - Hexo
description: 一句话摘要，会显示在首页最新文章中。
---
```

可选字段包括 `index_img`（首页卡片封面）、`banner_img`（文章页头图）、`comments`（设为 `false` 关闭评论）与 `sticky`（置顶权重）。完整说明见 [开发与维护手册](docs/DEVELOPMENT.md)。

## 项目结构

```text
steven2004.github.io/
├─ source/
│  ├─ _posts/              文章（Markdown）
│  ├─ _data/hero_poems.yml  首页诗词数据
│  ├─ about/               关于页
│  ├─ css/                 自定义样式
│  ├─ js/                  交互脚本
│  └─ img/                 站点图片与封面
├─ layout/                 站点自有 EJS 视图
├─ scripts/                Hexo 构建钩子
├─ tools/                  快捷命令与浏览器检查
├─ docs/                   开发文档与 README 截图
├─ _config.yml             站点配置
├─ _config.fluid.yml       主题配置
└─ package.json
```

## 更多文档

- [开发与维护手册](docs/DEVELOPMENT.md) — 部署原理、主题定制、数学公式、动效实现与常见问题
- [Hexo 文档](https://hexo.io/docs/)
- [Fluid 主题文档](https://hexo.fluid-dev.com/docs/guide/)
- [KaTeX 支持的语法](https://katex.org/docs/supported)

## 许可与联系

- 文章内容采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh) 许可协议，转载请注明出处。
- GitHub：[@CPLASF2049](https://github.com/CPLASF2049)
- 邮箱：<hust_steven2004@163.com>
- RSS：<https://cplasf2049.github.io/steven2004.github.io/atom.xml>
