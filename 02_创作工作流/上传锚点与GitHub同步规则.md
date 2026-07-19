---
title: 上传锚点与 GitHub 同步规则
created: 2026-07-20
updated: 2026-07-20
tags:
  - workflow/ai-video
---

# 上传锚点与 GitHub 同步规则

> [!important] 双层锚点制度
> 原始高分辨率锚点是本地生产母版；上传锚点是同一人物、场景或品牌锚点的轻量派生副本。两者锚定含义一致，但用途不同，上传锚点不得反向覆盖原始母版。

## 强制规则

1. 本地图片生成、精修、身份、场景与品牌核验，以及成片验收，只使用原始高分辨率锚点。
2. GitHub 上传、在线预览和 Markdown 展示统一使用 `attachments/上传锚点/` 中的一一对应小图；人物、场景和品牌小图都属于上传锚点。
3. 上传锚点最长边为 1600 像素、JPEG，单张不得超过 2 MB。
4. 原图保留在本地原目录，不覆盖、不删除；同步插件必须排除原始锚点目录。
5. 每张小图必须在 `attachments/上传锚点/上传锚点清单.json` 保存原图路径、原图哈希、小图路径、小图哈希、尺寸与体积。
6. 原始锚点更新后，必须重新生成对应上传锚点；哈希不一致时禁止上传。
7. `08_原始项目副本` 不是正式上传锚点池，不从其中重复派生上传图。

## 当前状态

- 仓库：`咖啡馆AI视频`
- 当前上传锚点：11 张。
- 清单：`attachments/上传锚点/上传锚点清单.json`。

## 对应关系

| 原始锚点 | 上传锚点 | 原图体积 | 小图体积 |
|---|---|---:|---:|
| `attachments/场景锚点/睿墨咖啡4K母版/A01_外立面日景_NanoBananaPro_4K.jpg` | `attachments/上传锚点/场景锚点/睿墨咖啡4K母版/A01_外立面日景_NanoBananaPro_4K_上传锚点.jpg` | 8.91 MB | 230 KB |
| `attachments/场景锚点/睿墨咖啡4K母版/A02_外立面夜景_NanoBananaPro_4K.jpg` | `attachments/上传锚点/场景锚点/睿墨咖啡4K母版/A02_外立面夜景_NanoBananaPro_4K_上传锚点.jpg` | 8.23 MB | 200 KB |
| `attachments/场景锚点/睿墨咖啡4K母版/A04_入店纵向全景_NanoBananaPro_4K.jpg` | `attachments/上传锚点/场景锚点/睿墨咖啡4K母版/A04_入店纵向全景_NanoBananaPro_4K_上传锚点.jpg` | 8.26 MB | 202 KB |
| `attachments/场景锚点/睿墨咖啡4K母版/A05_反向全景_NanoBananaPro_4K.jpg` | `attachments/上传锚点/场景锚点/睿墨咖啡4K母版/A05_反向全景_NanoBananaPro_4K_上传锚点.jpg` | 8.18 MB | 212 KB |
| `attachments/场景锚点/睿墨咖啡4K母版/A06_吧台顾客视角_NanoBananaPro_4K.jpg` | `attachments/上传锚点/场景锚点/睿墨咖啡4K母版/A06_吧台顾客视角_NanoBananaPro_4K_上传锚点.jpg` | 8.35 MB | 236 KB |
| `attachments/场景锚点/睿墨咖啡4K母版/A07_后场操作台_NanoBananaPro_4K.jpg` | `attachments/上传锚点/场景锚点/睿墨咖啡4K母版/A07_后场操作台_NanoBananaPro_4K_上传锚点.jpg` | 7.87 MB | 198 KB |
| `attachments/场景锚点/睿墨咖啡4K母版/A08_休闲散座区_NanoBananaPro_4K.jpg` | `attachments/上传锚点/场景锚点/睿墨咖啡4K母版/A08_休闲散座区_NanoBananaPro_4K_上传锚点.jpg` | 8.21 MB | 216 KB |
| `attachments/场景锚点/睿墨咖啡4K母版/A09_靠窗卡座_NanoBananaPro_4K.jpg` | `attachments/上传锚点/场景锚点/睿墨咖啡4K母版/A09_靠窗卡座_NanoBananaPro_4K_上传锚点.jpg` | 7.61 MB | 188 KB |
| `attachments/场景锚点/睿墨咖啡4K母版/A10_品牌氛围角_NanoBananaPro_4K.jpg` | `attachments/上传锚点/场景锚点/睿墨咖啡4K母版/A10_品牌氛围角_NanoBananaPro_4K_上传锚点.jpg` | 7.49 MB | 177 KB |
| `attachments/场景锚点/睿墨咖啡4K母版/A11_咖啡机英雄特写_NanoBananaPro_4K.jpg` | `attachments/上传锚点/场景锚点/睿墨咖啡4K母版/A11_咖啡机英雄特写_NanoBananaPro_4K_上传锚点.jpg` | 7.59 MB | 197 KB |
| `attachments/场景锚点/睿墨咖啡4K母版/A12_磨豆手冲操作台_NanoBananaPro_4K.jpg` | `attachments/上传锚点/场景锚点/睿墨咖啡4K母版/A12_磨豆手冲操作台_NanoBananaPro_4K_上传锚点.jpg` | 7.96 MB | 212 KB |
