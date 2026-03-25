---
layout: doc
title: 币安电脑端
description: TradeGrabber 账户开通与 API 绑定常见问题：币安电脑端。
brand_subtitle: 账户开通与 API 绑定
top_link:
  label: 返回首页
  url: /
meta:
  - 教程
  - 币安
  - 电脑端
toc:
  - label: 什么是子账户？
    id: what-is-subaccount
  - label: 前置条件
    id: prerequisites
  - label: 开通子账户
    id: create-subaccount
  - label: 绑定子账户 API
    id: bind-api
permalink: /account-api-binding/binance-desktop/
---

# 币安电脑端

本页已根据你现有的帮助中心内容迁移整理，覆盖币安官网端的子账户开通与 API 绑定流程。

<div class="callout">
  开始前请确认访问的是币安官网 <code>https://www.binance.com/zh-CN</code>，并已完成实名认证和 2FA。
</div>

<h2 id="what-is-subaccount">什么是子账户？</h2>

用户可以在主账户下开通多个子账户，用于策略分离、资金隔离和风险管理。绑定完成后，不建议随意挪动子账户内资产。

<h2 id="prerequisites">前置条件</h2>

- 确认登录的是币安官网 `https://www.binance.com/zh-CN`。
- 完成身份认证。
- 启用双重身份验证（2FA）。

<h2 id="create-subaccount">开通子账户</h2>

1. 登录币安官网，在右上角点击头像，进入【子账户】。
2. 在左侧选择【子账户】-【账户管理】；首次创建时先点击【激活】。
3. 点击右上角【创建子账户】。
4. 填写表单，只能使用未绑定过币安主账户或子账户的邮箱地址。
5. 输入验证码并完成认证。
6. 创建成功后，子账户会显示在列表中。

<h2 id="bind-api">绑定子账户 API</h2>

1. 左侧菜单选择【子账户】-【API 管理】。
2. 点击【创建 API】，选择【系统生成】。
3. 点击【邮箱】，选择刚创建的子账户邮箱，API 标签可自定义填写。
4. 再次通过验证。
5. 先复制保存【API 密钥】和【密钥】。
6. 下滑页面，选择【只访问受信任的 IP】，填入我们提供的白名单 IP。
7. 在 API 权限处勾选【允许现货及杠杆交易】。
8. 点击【保存】。

<div class="callout">
  币安侧通常是先生成密钥，再补充白名单和交易权限。白名单 IP 按你们提供的地址填写。
</div>
