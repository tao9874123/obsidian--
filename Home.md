---
tags:
  - MOC
created: 2026-06-17
---

# 🏠 Home

> 从这里出发，找到任何你需要的东西。

## 快速入口

- [[00-收件箱/收件箱|📥 收件箱]] — 还没归类的零散笔记
- [[日记/2026-06-17|📅 今日日记]]

## 知识领域

- [[10-笔记/技术|💻 技术]]
- [[10-笔记/阅读|📚 阅读]]
- [[10-笔记/想法|💡 想法]]

## 进行中的项目

```dataview
TABLE file.ctime as "创建时间"
FROM "20-项目"
WHERE status = "active"
SORT file.ctime DESC
```

## 最近更新

```dataview
LIST
FROM "10-笔记" OR "20-项目"
SORT file.mtime DESC
LIMIT 5
```
