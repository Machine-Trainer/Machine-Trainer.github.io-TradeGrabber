---
layout: doc
title: 欧易网页端
description: TradeGrabber 账户开通与 API 绑定常见问题：欧易网页端。
brand_subtitle: 账户开通与 API 绑定
top_link:
  label: 返回首页
  url: /
meta:
  - 教程
  - 欧易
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
permalink: /account-api-binding/okx-web/
---

# 欧易网页端

本页已根据你现有的帮助中心内容迁移整理，覆盖欧易官网端的子账户开通与 API 绑定流程。

<div class="callout">
  开始前请确认访问的是欧易官网 <code>https://www.okx.com/zh-hans</code>，并已完成实名认证和 2FA。
</div>

<h2 id="what-is-subaccount">什么是子账户？</h2>

用户可以在主账户下开通多个子账户，用于策略分离、资金隔离和风险管理。绑定完成后，不建议随意挪动子账户内资产。

<h2 id="prerequisites">前置条件</h2>

- 确认登录的是欧易官网 `https://www.okx.com/zh-hans`。
- 完成身份认证。
- 启用双重身份验证（2FA）。

<div class="figure-grid">
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2FWDldx4QM7zc10vXT92u9-2Fq1.png" alt="欧易网页端前置条件截图 1">
    <figcaption>先确认账户已完成实名认证。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2F2jekletdk5QVaIuIsOqR-2Fq2.png" alt="欧易网页端前置条件截图 2">
    <figcaption>同时启用 2FA，便于完成后续验证。</figcaption>
  </figure>
</div>

<h2 id="create-subaccount">开通子账户</h2>

1. 登录欧易官网，在右上角点击头像，进入【子账户】。
2. 点击【创建子账户】。
3. 填写子账户表单，登录名尽量避免与其他用户重复。
4. 完成验证后，子账户会显示在列表中。
5. 从菜单中进入【子账户】页，准备继续创建 API。

<div class="figure-grid">
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2F7H2olcYZ3BPHKI0Rv7kw-2Fq3.png" alt="登录欧易官网后进入子账户">
    <figcaption>第 1 步：从头像菜单进入子账户。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2F2jmbSu1spxAYquqZkMRm-2Fq4.png" alt="点击创建子账户">
    <figcaption>第 2 步：创建子账户。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2Ff2Ay8TnOldzvlSkCAz32-2Fq5.png" alt="填写子账户表单">
    <figcaption>第 3 步：填写表单，登录名尽量独特。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2FzXzHECBmtViGKBwct4jQ-2Fq6.png" alt="子账户创建成功后显示在列表中">
    <figcaption>第 4 步：验证通过后，子账户会显示在列表中。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2FhaRUDfYTN5G7ujHjdngN-2Fq7.png" alt="点击菜单中的子账户">
    <figcaption>第 5 步：继续进入子账户菜单。</figcaption>
  </figure>
</div>

<h2 id="bind-api">绑定子账户 API</h2>

1. 在菜单中选择【API】，然后点击【创建 API key】。
2. 在账户栏选择刚刚创建的子账户。
3. 用途选择【API 交易】。
4. 填写我们提供的 IP 地址白名单。
5. 在默认“已读”权限基础上，额外勾选【交易】权限。
6. 验证通过后点击【完成】。
7. 在 API 列表中点击【查看】。
8. 再次通过验证后，保存【API key】、【密钥】和【API 密码】。

<div class="callout">
  权限建议：开启“读取 + 交易”，不要开启提现权限。IP 白名单按你们提供的地址填写。
</div>

<div class="figure-grid">
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2FNS6cCHsU24J4dzPuwAv2-2Fq8.png" alt="进入 API 并创建 API key">
    <figcaption>先进入 API 菜单并创建 API key。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2FjQy3TfzlFBeBjJilUWJw-2Fq9.png" alt="选择刚创建的子账户">
    <figcaption>在账户栏中选择刚创建的子账户。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2FOfKs7Q8AcpdyZIEr6B7T-2Fq10.png" alt="选择 API 交易并填写白名单">
    <figcaption>用途选 API 交易，填写 IP 白名单并勾选交易权限。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2Fgv7x8rQj9ixH9qqVca5Q-2Fq11.png" alt="创建完成">
    <figcaption>验证通过后完成创建。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2Foea1tHyaG5plpqUGZxKO-2Fq12.png" alt="在列表中查看 API">
    <figcaption>在 API 列表中点击查看。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2F1kzAWLoRNRH23aToxQEL-2Fq13.png" alt="再次通过验证">
    <figcaption>查看详情前可能需要再次通过验证。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2FKZKnULZfNto6wD4V6he0-2Fq14.png" alt="保存 API key 密钥和 API 密码">
    <figcaption>最后保存 API key、密钥和 API 密码。</figcaption>
  </figure>
</div>
