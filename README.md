# Yiqi Guo · 个人网站

网址：<https://yiqi-guo.github.io>

基于 [al-folio](https://github.com/alshedivat/al-folio)（Jekyll，MIT 许可）。推送到 `main` 后，GitHub Actions 会自动构建，并发布到 `gh-pages` 分支。

## 改什么内容 → 编辑哪个文件

| 内容 | 文件 |
|---|---|
| 首页简介、头像旁的信息（两类访客共用，保持中立） | `_pages/about.md` |
| 研究兴趣、研究经历（给 PhD 招生看） | `_pages/research.md` |
| 求职意向、技能、工作许可（给招聘方看） | `_pages/work.md` |
| 头像 | `assets/img/MyPhoto_Avatar.jpg`（换图后同时改 `_pages/about.md` 的 `image` 和 `_config.yml` 的 `og_image`） |
| 网站标题、名字、描述 | `_config.yml` 顶部 |
| 邮箱、GitHub、LinkedIn、Scholar 图标 | `_data/socials.yml` |
| 简历 / 学术 CV | `assets/pdf/Yiqi_Guo_Industry_Resume.pdf` 和 `assets/pdf/Yiqi_Guo_Academic_CV.pdf`（见下方“简历 PDF”） |
| 项目 | `_projects/`：复制 `0_template.md`，改名并删掉 `published: false`；再到 `_pages/research.md` 的列表里加一行链接（projects 列表页目前隐藏） |
| 爱好 / 生活照片 | `_pages/life.md`，图片放在 `assets/img/` |
| 论文 | `_bibliography/papers.bib`（BibTeX），然后把 `_pages/publications.md` 改成 `nav: true` |
| GitHub 仓库卡片（目前隐藏） | `_data/repositories.yml`；要显示时删掉 `_pages/repositories.md` 里的 `published: false` |
| 博客文章 | 新建 `_posts/YYYY-MM-DD-title.md`，然后把 `_pages/blog.md` 改成 `nav: true` |
| 新闻 / 动态 | 新建 `_news/YYYY-MM-DD-short-name.md`，然后在 `_pages/about.md` 里把 `announcements.enabled` 改成 `true`。格式见下方 |

导航栏的顺序由每个页面的 `nav_order` 决定。页面设置 `nav: false` 就会从导航栏隐藏，但仍然能通过网址访问。

新闻条目格式（`_news/2026-12-01-example.md`）：

```markdown
---
layout: post
date: 2026-12-01
inline: true
related_posts: false
---

Started a new project on ...
```

## 简历 PDF

简历和学术 CV 都以 Overleaf 上的 LaTeX 为准，网站只放导出的 PDF。

1. 在 Overleaf 导出**不含手机号**的版本。
2. 覆盖对应的文件，然后推送：
   - 一页求职简历：`assets/pdf/Yiqi_Guo_Industry_Resume.pdf`
   - 学术 CV：`assets/pdf/Yiqi_Guo_Academic_CV.pdf`

`/cv` 页面会同时提供两个下载链接，预览区显示学术 CV。`/work` 页面和首页的 PDF 图标指向求职简历，`/research` 页面指向学术 CV。

带手机号的完整版只用于投递，不要放进网站。`assets/pdf/Yiqi_Guo_Resume_General.pdf` 已经加进 `.gitignore`，放在这个名字下不会被提交。

## 本地预览（可选）

- **不装任何东西**：在 GitHub 仓库页面点 **Code → Codespaces**，会按 `.devcontainer` 配置自动打开环境，再运行 `bundle exec jekyll serve`。
- **Docker**：运行 `docker compose up`，打开 <http://localhost:8080>。
- **Ruby**：先 `bundle install`，再 `bundle exec jekyll serve`，打开 <http://localhost:4000>。

更多定制方法见 `docs/CUSTOMIZE.md`。
