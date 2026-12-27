---
title: 'WordPress Studio——本地的WordPress'
abbrlink: wordpress-studio
permalink: /2026/wordpress-studio.html
author: 木鱼精灵
date: 2026-04-16 22:21:46
updated: 2026-04-16 22:21:46
aliases:
categories: [it]
tags:
---
WordPress Studio 是WordPress 发布的一款本地软件（Windows、macOS），用来在本地创建网站，能快速创建一个网站——不需要搭建服务器环境、不需要数据库，即开即用，标准 WordPress 后台。

<!-- more -->

史上最简单建站：WordPress Studio 发布，只需点两下鼠标，就能创建一个网站

# WordPress 是什么？
WordPress 是世界上最受欢迎的内容管理系统(CMS)和网站建设平台，它是一个开源软件，基于 PHP 语言和 MySQL 数据库开发。根据 W3Techs 的统计，「在我们所知的内容管理系统网站中，有 62.5% 使用 WordPress ，而所有网站中有 43.6%使用了 WordPress 」。

# WordPress Studio 是什么？
WordPress 将原本需要配置服务器、数据库的过程打包进了 Studio，变成了一站式、即开机用的工具。
这带来几个方便之处：
- 开发者可以更快速、更标准的创建主题、插件
- 更简单的创建演示站点*
- 导出数据：迁移到生产环境下
- WordPress Studio 可以与 WordPress.com 结合，创建一个临时演示网站。

# 基本操作
1. 官网（https://developer.wordpress.com/studio/ ）下载安装包。
2. 启动WordPress Studio ，初始化站点，设置管理员密码（用户名、邮箱与原站保持一致）。
3. 关键：由于 Studio 使用 SQLite 数据库，这与大多数线上虚拟主机（通常使用 MySQL）在技术架构上不同。因此，直接使用普通的备份插件（如 UpdraftPlus）进行迁移可能会失败。**不使用Studio自带的导入导出工具，直接登录本地站点**（如：http://localhost:8881/ ）。
4. 安装插件（如：WordPress 导入工具，Simply Static等）。
5. 使用WordPress 导入工具导入原站导出的**XML文档**，选择管理用户。
6. 安装主题（如：二〇一七）。
7. 设置固定链接格式（如：/%post_id%.html）。
8. 本地预览。

# 高级操作
WordPress Studio还支持和wordpress.com的站点同步，点击同步-连接站点即可。只是：**同步支持仅限于商务版套餐及更高级别的套餐**。

# 其他方案
在 Windows 上搭建 Apache、PHP、MySQL 环境主要有两种方式：**使用集成环境（如 XAMPP）或手动逐项安装**。对于大多数用户，尤其是初学者，集成环境是最高效的选择。


| 特性 | ✅ 使用集成环境 (XAMPP, WampServer) | ⚙️ 手动逐项安装 |
| :--- | :--- | :--- |
| **安装难度** | 极低，一键下载安装即可使用。 | 较高，需分别下载、配置和关联三个独立软件。 |
| **配置复杂度** | 极低，开箱即用，图形化界面（如XAMPP控制面板）管理服务。 | 较高，需手动修改多个配置文件和环境变量。 |
| **适用人群** | 初学者、追求效率的开发者、需要快速搭建测试环境者。 | 进阶开发者、需要高度定制环境、希望深入理解各组件工作原理者。 |
| **灵活性** | 较高，可满足绝大部分本地开发和测试需求。 | 极高，可精确控制每个软件的版本、模块和配置参数。 |
| **学习价值** | 较低，降低了上手门槛，但也隐藏了底层细节。 | 较高，通过手动配置能深入理解服务器环境的工作原理。 |

---

## 🚀 方案一：使用集成环境 (XAMPP / WampServer)
这是最快、最稳妥的搭建方式。

## 🛠️ 方案二：手动逐项安装 (进阶)
如果选择手动安装，通常建议的顺序是：**PHP -> MySQL -> Apache**。

## 🚀 方案三：安卓手机手动安装 (另类)
利用AndroPHP和Feel FTP（或者其他FTP管理器）在安卓手机上搭建一个Wordpress博客。

## 💡 如何选择？给 WordPress 用户的特别建议

*   **追求快速上手**：直接选择集成环境（如 XAMPP），仅需 5 分钟即可开始安装 WordPress。
*   **计划长期使用**：希望稳定运行多个版本 PHP、精细控制环境，手动安装是更合适的选择。
*   **专为 WordPress 开发者**：推荐使用免费专有工具 **LocalWP**，它专为 WordPress 开发设计，开箱即用，能极大简化本地开发流程。LocalWP 是一个完整的设计系统，其中包括 WordPress 页面构建器插件和框架主题。
