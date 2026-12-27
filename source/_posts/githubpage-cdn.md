---
title: '切换了GitHubPage的CDN'
abbrlink: githubpage-cdn
permalink: /2026/githubpage-cdn.html
author: 木鱼精灵
date: 2026-09-19 11:32:26
updated: 2026-09-19 11:32:26
aliases:
categories: [it]
tags:
---
将GitHubPage的CDN从腾讯云国际站切换到腾讯云国内站。

<!-- more -->

之前按照攻略，申请了腾讯云国际站的EdgeOne，国际站的用户不能选择大陆用户，自然也不能实名，从而也无法使用中国大陆CDN，加速区域只能选择“全球可用区（不含中国大陆）”。
今天用腾讯云国内站申请了免费的EdgeOne，学名是“边缘安全加速平台 EO”，在Makers服务里面创建新项目，同步GitHub仓，发布mysay.muyu.org，加速区域选择“全球可用区（含中国大陆）”，速度肉眼可见还是快一些。
也申请了免费的https，也挺快捷方便，生效都很快。