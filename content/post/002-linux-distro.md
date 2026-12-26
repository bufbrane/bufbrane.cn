+++
date = '2026-12-26T20:39:00+08:00'
draft = false
title = 'Linux发行版：从夯到拉'
url = 'posts/linux-distro.html'
categories = '观点'
+++

从夯到拉锐评一下主流Linux发行版，纯主观（部分可能带有怨念），非严肃文章，如果有共鸣就图一乐呗，如果反对那岂不美哉～

> 评价体系：夯 > 顶级 > 人上人 > NPC > 拉

只涵盖本人长期使用（夯、顶级、人上人）或深度体验过（NPC、拉）的发行版。公平起见，分为通用发行版和特定领域发行版。

我对Linux发行版的态度是，没有全能的发行版，只有最适合目标场景的发行版；另外，小孩子才做选择，成年人我全都要（Windows、macOS、Linux裸金属三持）。

下面正文开始。

# 通用发行版

## Ubuntu

Ubuntu是我入坑Linux的第一个发行版，那时还是8.04 LTS；但从22.04 LTS起我就彻底放弃Ubuntu及其衍生版了。

Ubuntu有自己的技术主张，比如早期放弃GNOME转投Unity（后来又回归GNOME），使用Wubi降低双系统安装难度等；Ubuntu确实是对新手友好的发行版，但当积攒起足够多的用户基数后，Ubuntu就开始夹带私货了，包括但不限于强推Snap（早年Snap在国内网络环境下几乎不可用）、在MOTD里打广告、魔改GNOME等，以及从未被解决的“内部错误”（哪怕是改用Linux Mint都逃不掉）；

但是在全民机器学习的时代，Ubuntu就是事实上的炼丹炉指定发行版（虽然这可能并非Canonical本意；但Canonical最终还是接下了这一既定事实），捏着鼻子也得用（但别盲目追求新版本，像是22.04 LTS这种老版本的兼容性往往更好，而且上述问题在非GUI环境下并不显著且容易被解决）。

Ubuntu给到人上人。

另，Linux Mint（含LMDE）给到顶级，具体评价留到以后展开。

## Debian

当我有了一定的Linux发行版使用经验且对Ubuntu开始产生不满之后，Debian作为某种更纯粹的Ubuntu平替便出现在了选项中。

Debian最大的优点是“稳”；稳可以有好几重理解，比如软件更新绝不会把系统搞挂掉（Arch Linux退出了群聊），比如社区足够大且发展决策始终由开源社区把控，不会突然就寄了（CentOS退出了群聊），比如对所有系统组件一视同仁，不会主动替用户做选择（Ubuntu退出了群聊）；但是“稳”的代价是什么呢？软件老旧且软件版本被系统大版本锁死，缺乏对特定用途和场景的优化（不过这也催生了整个Debian系发行版的生态繁荣，于是乎Debian的保守又何尝不是“守夜人”？）；

Debian的优势场景在于“基础设施”四个字，无论是容器场景、嵌入式场景还是服务器场景，Debian不一定是最好的那个，但一定是最通用的那个；然而如果是想用于PC桌面环境，那还是考虑用Debian的衍生版吧（比如LMDE就很不错）。

Debian给到夯。

另，deepin给到拉完了（八年前我会给到人上人，但现在只会给到拉完了），具体评价留到以后展开。

## Fedora Linux

Fedora Linux给人的感觉是：像个正经的商用产品（而非Ubuntu那样的草台班子）；拿来当开发机是很舒服的，但仍免不了偶尔与SELinux斗智斗勇（矛盾的关键并不在于SELinux该不该开，而是合规与效率之间的冲突，但这不是Linux发行版要解决的问题）。

至于Atomic Desktops（比如Fedora Sliverblue）嘛，我为什么不用macOS + homebrew呢？

Fedora Linux给到夯。

另，CentOS Stream给到NPC，具体评价留到以后展开。

另另，AlmaLinux给到顶级，具体评价留到以后展开。

## Arch Linux

> 粉丝行为请勿上升偶像。

老实说，Arch Linux应当被归类为学习用途的特定领域发行版而非通用发行版，ArchWiki是它的精华，bleeding edge是它的特色，但`pacman`的能力不足拖累了Arch Linux的可靠性；至于说高度自定义嘛，`pacstrap`和`debootstrap`又有多大区别呢？

Arch Linux给到人上人。

另，Manjaro Linux给到NPC，具体评价留到以后展开。

## Gentoo Linux

> 这是最好的时代，也是最坏的时代。

好消息是，如今的主流笔记本电脑性能已经足够强，编译发行版默认配置的Linux内核只需要一两个小时，在此基础上我自己再投入精力裁剪内核（以至于几乎裁剪成了嵌入式内核），终于是将内核编译用时缩减到了十几分钟；然而坏消息是，如今`-march=native`已经几乎榨不出额外性能了，而且官方仓库也提供二进制包了；Gentoo Linux的生态位已经所剩不多了，也许某一天会被归类为交叉编译用途的特定领域发行版吧。

Gentoo Linux给到人上人。

## NixOS

> 重型武器。

作为另类发行版，NixOS在自己的舒适圈内是无敌的，但离开了舒适圈那可就只剩无尽的痛苦了；关键是这一堆痛苦并不是NixOS自身造成的（极为陡峭的学习曲线除外），只能说它也有它的难处。

Nix + Home Manager可以给到顶级，但NixOS只能给到人上人，具体评价留到以后展开。

## AOSC OS

> 龙芯用户的布洛芬。

AOSC OS给到NPC，具体评价留到以后展开。

# 特定领域发行版

## Proxmox

> 小孩子才做选择，成年人我全都要。

Proxmox（Virtual Environment和Backup Server）给到夯，具体评价留到以后展开。

## Alpine Linux

> 露营时的瑞士军刀。

Alpine Linux给到顶级，具体评价留到以后展开。

## RaspberryPi OS

> 软硬件结合的典范。

RaspberryPi OS给到顶级，具体评价留到以后展开。

## OpenWRT

> 润物细无声。

OpenWRT给到人上人，具体评价留到以后展开。

## Linux From Scratch

> Cookbook.

LFS给到NPC，具体评价留到以后展开。