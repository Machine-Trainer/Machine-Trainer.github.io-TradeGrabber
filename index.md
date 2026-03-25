---
layout: doc
title: 帮助文档
description: TradeGrabber GitHub Pages 文档站，聚焦账户开通、API 绑定与常见问题。
brand_subtitle: GitHub Pages 文档站
top_link:
  label: 进入欧易手机端文档
  url: /account-api-binding/okx-mobile/
meta:
  - 文档首页
toc:
  - label: 文档说明
    id: docs-overview
  - label: 当前站点结构
    id: sections
footer_note: 推荐在 GitHub Pages 中将发布目录指向仓库根目录，并保持所有文档页面使用目录式路径。
---

# TradeGrabber 帮助中心

<div class="hero-card hero-card-doc" id="docs-overview">
  <div class="eyebrow">Markdown + Jekyll</div>
  <p class="lede">
    这个仓库已经按 GitHub Pages 原生可维护的 Markdown 文档站方式组织。后续你主要维护各个 <code>.md</code> 页面，不需要继续手写整页 HTML。
  </p>
  <div class="actions">
    <a class="button primary" href="{{ '/account-api-binding/okx-mobile/' | relative_url }}">查看示例页面</a>
    <a class="button secondary" href="#sections">查看站点结构</a>
  </div>
</div>

<h2 id="sections">当前站点结构</h2>

<div class="section-grid">
  <article class="card">
    <h3>1. 首页</h3>
    <p>用于承接访问入口，说明文档范围、推荐阅读顺序和核心分类。</p>
    <a href="{{ '/' | relative_url }}">打开首页</a>
  </article>
  <article class="card">
    <h3>2. 账户开通与 API 绑定</h3>
    <p>已按交易所和端类型拆分为欧易手机端、欧易网页端、币安手机端、币安电脑端。</p>
    <a href="{{ '/account-api-binding/okx-mobile/' | relative_url }}">查看首个页面</a>
  </article>
  <article class="card">
    <h3>3. FAQ 与后续扩展</h3>
    <p>已补充钱包绑定、算力、跟单策略三个 FAQ 类别，便于后续继续扩展。</p>
    <a href="{{ '/faq/' | relative_url }}">查看 FAQ 入口</a>
  </article>
</div>
