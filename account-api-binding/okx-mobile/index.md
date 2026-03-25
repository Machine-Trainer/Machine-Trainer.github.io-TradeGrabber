---
layout: doc
title: 欧易手机端
description: TradeGrabber 账户开通与 API 绑定常见问题：欧易手机端。
brand_subtitle: 账户开通与 API 绑定
top_link:
  label: 返回首页
  url: /
meta:
  - 教程
  - 欧易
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
footer_note: 当前页面内容已从原帮助中心迁移并重新结构化。
permalink: /account-api-binding/okx-mobile/
---

# 欧易手机端

本页已根据你现有的帮助中心内容迁移整理，覆盖欧易 App 端的子账户开通、前置验证与 API 绑定流程。

<div class="callout">
  建议用户先完成实名认证与 2FA，再开始创建子账户和 API。若中途验证失败，优先返回检查前置条件。
</div>

<h2 id="what-is-subaccount">什么是子账户？</h2>

用户可以在主账户下开通多个子账户，用于策略分离、资金隔离和风险管理。绑定完成后，不建议随意挪动子账户内资产，避免影响策略正常运行。

<h2 id="prerequisites">前置条件</h2>

- 完成身份认证。
- 启用双重身份验证（2FA）。

<div class="figure-grid">
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2FWDldx4QM7zc10vXT92u9-2Fq1.png" alt="欧易手机端前置条件截图 1">
    <figcaption>先确认账户已完成实名认证。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2F2jekletdk5QVaIuIsOqR-2Fq2.png" alt="欧易手机端前置条件截图 2">
    <figcaption>同时启用 2FA，便于顺利通过后续验证。</figcaption>
  </figure>
</div>

<h2 id="create-subaccount">开通子账户</h2>

1. 登录欧易 App，在右上角进入【设置中心】。
2. 点击【切换账户】，再点击【创建子账户】。
3. 选择【标准账户】。
4. 填写子账户表单。建议使用独特的登录名，避免因重名导致无法创建。
5. 完成验证后，子账户会出现在列表中，再切换到刚创建的子账户。

<div class="figure-grid">
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2Fk17Mr1N09iDwGgVuIrYI-2Fw1.png" alt="登录欧易后进入设置中心">
    <figcaption>第 1 步：登录后进入设置中心。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2FI5AnEs2tavUt8KtLDj5y-2Fw2.png" alt="点击切换账户并创建子账户">
    <figcaption>第 2 步：切换账户并创建子账户。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2FJ1305d0nXDGLbNuOWlYf-2Fw3.png" alt="选择标准账户">
    <figcaption>第 3 步：选择标准账户。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2Fnu0mYw0UJbryq3aNnHbX-2Fw4.png" alt="填写子账户表单">
    <figcaption>第 4 步：填写表单，登录名尽量避免重复。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2F2NAvGFqdxOddVTkBNF3W-2Fw5.png" alt="创建成功后切换到子账户">
    <figcaption>第 5 步：验证通过后切换到新建的子账户。</figcaption>
  </figure>
</div>

<h2 id="bind-api">绑定子账户 API</h2>

1. 先切换到刚创建的子账户。
2. 进入【用户中心】，重新检查子账户的验证方式。若使用手机号验证，该手机号不能与其他欧易主账户或子账户重复绑定。
3. 回到设置中心，在页面底部点击【API】。如果没有看到 API 功能，先将 App 更新到最新版本。
4. 点击【创建 API key】。
5. 用途选择【API 交易】。
6. 填写我们提供的 IP 地址白名单。
7. 在默认“已读”权限基础上，额外勾选【交易】权限。
8. 完成验证后，点击【显示详情】。
9. 记录并保存【API key】、【Secret key】和【API 密码】。

<div class="callout">
  权限建议：开启“读取 + 交易”，不要开启提现权限。IP 白名单按你们提供的地址填写。
</div>

<div class="figure-grid">
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2Fb6VGFzkxgJhsnHW8cjMl-2Fw6.png" alt="切换到子账户">
    <figcaption>先确认当前已切换到子账户。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2FSbpG5hHPRYWdZGPY3Daj-2Fw71.png" alt="检查用户中心验证方式 1">
    <figcaption>在用户中心检查验证方式。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2FsYto0Re5hjbIY8mK2brF-2Fw72.png" alt="检查用户中心验证方式 2">
    <figcaption>手机号验证不可与其他欧易账户重复绑定。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2FIkmid1eWIagwHcW0S3a7-2Fw8.png" alt="在设置中心底部找到 API">
    <figcaption>在设置中心底部找到 API 入口。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2FF4FM6zWNHDsRWtHH9yr3-2Fw9.png" alt="创建 API key">
    <figcaption>点击创建 API key。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2FEVWqmJ0OyuDwp7nKloZ9-2Fw10.png" alt="选择 API 交易并填写白名单">
    <figcaption>用途选 API 交易，填入 IP 白名单，并勾选交易权限。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2FZzqhV39SkprWDQW1d1iL-2Fw11.png" alt="创建成功后显示详情">
    <figcaption>创建成功后进入详情页。</figcaption>
  </figure>
  <figure class="figure">
    <img src="../../assets/images/gitbook/misc-spaces-2FhBpLIMTlemYnbevNbePR-2Fuploads-2F0mszUyuR7TAIcuRobPBA-2Fw12.png" alt="复制 API key Secret key 和 API 密码">
    <figcaption>最后保存 API key、Secret key 和 API 密码。</figcaption>
  </figure>
</div>

## 常见检查点

- 验证无法通过时，先检查是否已完成实名认证和 2FA。
- 看不到 API 入口时，先确认欧易 App 是否为最新版本。
- 手机号验证异常时，确认该号码未绑定到其他欧易主账户或子账户。
- API 创建完成后，务必妥善保存 API key、Secret key 和 API 密码，离开详情页后可能无法再次完整查看。
