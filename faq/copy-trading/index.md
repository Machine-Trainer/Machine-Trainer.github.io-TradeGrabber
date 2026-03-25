---
layout: doc
title: 跟单策略问题
description: TradeGrabber 跟单策略 FAQ。
brand_subtitle: FAQ
top_link:
  label: 返回首页
  url: /
meta:
  - FAQ
  - 跟单
toc:
  - label: Q1
    id: q1
  - label: Q2
    id: q2
  - label: Q3
    id: q3
permalink: /faq/copy-trading/
---

# 跟单策略问题

<h2 id="q1">Q1：策略数据是真实的吗？</h2>

是的，数据来自平台自有账户的真实运行情况。

<h2 id="q2">Q2：开始跟单策略需要满足哪些条件？</h2>

- API 状态正常，权限正确，白名单 IP 正确。
- 子账户的 USDT 不低于策略要求的最低金额。
- 算力大于或等于 0。

<h2 id="q3">Q3：策略订单有哪些结束情况？</h2>

- 正常达到策略的结束触发条件。
- 用户修改了 API 设置，导致 API 失效，策略结束。
- 用户挪用交易账户资产，导致策略异常退出。
- 算力不足且未及时充值，策略结束。
