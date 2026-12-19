---
title: 使用 Cloudflare Pages 和 InfiniCLOUD 搭建个人免费图床
published: 2026-12-19
description: '记录使用 CloudFlare-ImgBed 在 Cloudflare Pages 上部署个人免费图床的过程，并以 InfiniCLOUD 的 WebDAV 作为存储后端，包含项目部署、KV 绑定、WebDAV 配置，以及保持本地目录结构的路径管理方式。'
image: 'https://bed.neb.dpdns.org/file/blog/posts/cloudflare-pages-infinicloud-imgbed/cover.avif'
tags: [Cloudflare Pages, InfiniCLOUD, 图床, 博客搭建]
category: '博客'
slug: cloudflare-pages-infinicloud-imgbed
---

## 前言

搭建博客需要使用图床分发图片，公共免费的图床要么限制多，要么不稳定甚至容易跑路。因此，白嫖一些更稳定的资源来自建图床或许是最好的方法。我这里使用 [CloudFlare-ImgBed](https://github.com/MarSeventh/CloudFlare-ImgBed) 项目在 Cloudflare 上部署图床服务，存储后端选择 [InfiniCLOUD](https://infini-cloud.net/en/index.html)。为什么不使用免费额度和性能都更好的 Cloudflare R2 对象存储呢，因为要绑银行卡才能使用，这令我不舒服。InfiniCLOUD 作为一个日本老牌网盘，注册即可享受免费 20 GB 存储空间，使用邀请码还可额外获得 5 GB（邀请别人还能继续获得空间），对于图床来说足够了。它支持 WebDAV，传输速度良好，且官方没有明确设置流量上限，简直图床存储后端圣体！但是需要注意，长期不活跃（未登录超过两年）的免费账号和其内存储的数据可能会被删除，需要偶尔登录保号。

不过，目前 InfiniCLOUD 因为注册人数过多，开启了 [排队机制](https://infini-cloud.net/en/news_20260420.html)，我 10 月 17 日注册，直到 12 月 18 日才排完队完成注册，等待了整整两个月。在这期间我使用 [Cloudinary](https://cloudinary.com/) 作为图床来过渡，但是它的使用体验和额度计算方式我不太喜欢，所以 InfiniCLOUD 完成注册之后我就立刻开始了图床的迁移。

## Cloudflare Pages 图床部署

> [Cloudflare Pages 部署](https://cfbed.sanyue.de/deployment/pages.html)

### 项目部署

首先，Fork 项目仓库：

::github{repo=MarSeventh/CloudFlare-ImgBed}

打开 [Cloudflare 主页](https://dash.cloudflare.com/)，在左侧侧边栏选择 **计算 > Workers 和 Pages**，点击 **创建应用程序 > 来自 Git 仓库 > 使用 GitHub 继续**（如果还没有关联过 GitHub 账号的话需要先登录和授权）。此时默认创建的是 Workers，点击小字 **继续前往 Pages**，点击导入现有的 Git 存储库的 **开始使用**，选择刚刚 Fork 的仓库，点击 **开始设置**，项目名称保持默认即可，其他设置如下：

- 生产分支：`main`
- 构建命令：`npm install`
- 构建输出目录：`/frontend-dist`

点击 **保存并部署**，等待首次部署完成。

### 数据库配置

需要创建数据库以存储文件元数据和图床配置，可选 Workers KV 或 D1 数据库，前者读性能更好、更适合读多写少的场景，但免费额度少于后者，不过足够使用了。这里先使用 Workers KV，如果额度不够再考虑 D1 数据库（切换需要迁移数据）。

在左侧边栏选择 **存储和数据库 > Workers KV**，点击 **创建 KV 命名空间**，名称填写 `img_url`，点击 **创建**。返回到 Pages 项目，在 **设置** 中找到 **绑定** 一栏，点击 **添加**，选择 **KV 命名空间**，变量名称填写 `img_url`（必须），然后选择刚刚添加的 KV 命名空间，保存。最后回到部署页面，重新部署，让数据库设置生效。

### 图床配置

部署完成后，图床页面应该就可以打开了。点击右下角 **系统管理**，在左上角进入 **系统设置 > 安全设置**，设置用户端上传密码和管理员账号密码以保证安全。其他自定义设置可以自由探索。进一步，可以设置自定义域名，参考：

[[astro-blog-setup-cloudflare-pages-deploy]]

## InfiniCLOUD WebDAV 存储渠道配置

在 [InfiniCLOUD](https://infini-cloud.net/en/index.html) 中打开 **My Page**，在 **Apps Connection** 栏中勾选 **Turn on Apps Connection** 并确认打开。此时会显示 WebDAV URL 和用户名密码，密码仅显示一次，需要妥善保存，可随时重置。

打开图床，在 **上传设置** 中，点击 **添加渠道**，填写刚刚的 WebDAV URL、用户名和密码，保存即可。可以进一步在 **网页设置 > 客户端设置** 中设置默认渠道类型和默认渠道名称（只有一个渠道时其实无所谓）。

## 命名与路径管理

对于默认的上传行为，上传的文件会使用 **时间戳 + 文件名** 的形式被重命名后存储，并且图片 URL 文件名也是这样的。我个人不太喜欢这种形式，更希望它能像本地目录一样去管理，与我本地备份的图片存储路径一致，且 URL 路径也一致。这样可以方便管理与迁移，以后不管迁移到什么图床（前提是支持自定义路径和文件名），只要把本地备份目录原样上传，URL 路径就能保持一致，只需在使用 URL 的地方批量替换前缀即可。

实现的方法是在图床的 **网页设置** 中，将 **默认命名方式** 改为 **仅原名**。需要注意的是，修改设置后不会同步到上传页，它在修改后只对新打开的上传页面生效，需要手动在上传页右下角打开上传设置做同样的修改，或者使用开发者工具清除本地存储后刷新页面。这样我们就避免了图片被重命名。在上传时，它支持直接上传文件夹，它会保留文件夹结构，自动创建文件夹，即可实现一致的目录。在右上角也可以输入上传的根目录，如果已有目录，可以通过目录树来选择，这对于增量上传是非常方便的。

至此，图床搭建和配置完成，开始使用！