---
layout: doc
title: 币安手机端
description: TradeGrabber 账户开通与 API 绑定常见问题：币安手机端。
brand_subtitle: 账户开通与 API 绑定
top_link:
  label: 返回首页
  url: /
meta:
  - 教程
  - 币安
  - 手机端
toc:
  - label: 什么是子账户？
    id: what-is-subaccount
  - label: 前置条件
    id: prerequisites
  - label: 开通子账户
    id: create-subaccount
  - label: 绑定子账户 API
    id: bind-api
permalink: /account-api-binding/binance-mobile/
---

# 币安手机端

本页已根据你现有的帮助中心内容迁移整理，覆盖 Binance App 端的子账户开通与 API 绑定流程。

<div class="callout">
  如果从未开通过币安子账户，需要先在网页端激活子账户功能，否则 App 内不会显示子账户入口。
</div>

<h2 id="what-is-subaccount">什么是子账户？</h2>

用户可以在主账户下开通多个子账户，用于策略分离、资金隔离和风险管理。绑定完成后，不建议随意挪动子账户内资产。

<h2 id="prerequisites">前置条件</h2>

- 完成身份认证。
- 启用双重身份验证（2FA）。

<h2 id="create-subaccount">开通子账户</h2>

1. 登录币安 App，在左上角进入【更多设置】。
2. 点击头像，进入账户信息页。
3. 点击【子账户】。若从未开通过子账户，需要先在网页端激活。
4. 点击【创建子账户】。
5. 填写表单，只能使用未绑定过币安主账户或子账户的邮箱地址。
6. 完成验证后，子账户会显示在列表中。

<h2 id="bind-api">绑定子账户 API</h2>

1. 左上角进入【帐号管理】，再进入【API 管理】。
2. 点击【创建 API】。
3. 选择【系统生成】。
4. 点击【邮箱】，选择刚创建的子账户邮箱，API 标签可自定义填写。
5. 再次通过验证。
6. 先复制保存【API 密钥】和【密钥】。
7. 下滑页面，选择【只访问受信任的 IP】，填入我们提供的白名单 IP。
8. 在 API 权限处勾选【允许现货及杠杆交易】。
9. 点击【保存】。

<div class="callout">
  币安侧通常是先生成密钥，再补充白名单和交易权限。白名单 IP 按你们提供的地址填写。
</div>
