# 发布到 GitHub 的步骤

按顺序在终端执行即可。完成后，把仓库地址填进简历「作品」或邮件里。

---

## 1. 在 GitHub 上新建仓库

1. 打开 https://github.com/new
2. **Repository name** 填：`writing-portfolio`（或你喜欢的名字，如 `ifanr-writing-samples`）
3. 选 **Public**
4. **不要**勾选 "Add a README"（本地已有）
5. 点 **Create repository**

---

## 2. 在本机推送代码

在终端里执行（把 `你的用户名` 换成你的 GitHub 用户名）：

```bash
cd "/Users/yifeilu/Documents/Obsidian Vault/work/writing-portfolio"
git init
git add .
git commit -m "Add writing portfolio: 2 articles"
git branch -M main
git remote add origin https://github.com/你的用户名/writing-portfolio.git
git push -u origin main
```

如果 GitHub 让你登录，按提示用浏览器或 token 完成认证。

---

## 3. 简历 / 邮件里怎么写

仓库建好后，你的作品链接是：

- **作品集首页**：`https://github.com/你的用户名/writing-portfolio`
- **作品一**：`https://github.com/你的用户名/writing-portfolio/blob/main/01-AI编程工具实测.md`
- **作品二**：`https://github.com/你的用户名/writing-portfolio/blob/main/02-OpenClaw与App生态.md`

在简历「作品」或邮件里写一句即可，例如：

> 作品链接：https://github.com/你的用户名/writing-portfolio

对方点进去就能在 README 里看到两篇的入口，再点进各 .md 文件即可阅读。
