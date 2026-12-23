---
title: "Nginx 502 排查记录"
date: 2026-12-12T09:00:00+08:00
slug: "nginx-502-debug"
categories: ["运维笔记"]
tags: ["Nginx"]
---

线上突然 502，先看 upstream 日志，再确认 php-fpm 进程状态。

排查顺序：

1. 看 nginx error.log
2. 看后端进程
3. 看连接数