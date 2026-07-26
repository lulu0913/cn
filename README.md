# Academic Homepage for GitHub Pages

这是一个可直接发布到 GitHub Pages 的中文版学术个人主页模板。

当前项目已经包含：

- 单页学术主页首页
- GitHub Pages 自动部署工作流
- 404 页面
- 头像占位图
- 适合继续替换成真实个人信息的内容结构

## 当前目录结构

- `index.html`：主页入口
- `styles.css`：样式文件
- `404.html`：错误页
- `assets/avatar-placeholder.svg`：头像占位图
- `.github/workflows/deploy.yml`：GitHub Pages 自动部署工作流
- `.nojekyll`：关闭 Jekyll 处理

## 已内置的页面模块

当前主页已经包含这些常见学术板块：

- Hero 首屏
- 个人简介 About
- 最新动态 News
- 论文与成果 Publications
- 项目与研究主题 Projects
- 经历与实习 Experience
- 荣誉与奖项 Honors
- 学术服务与扩展信息 Service
- 联系方式 Contact

## 如何替换成你自己的主页

优先修改以下内容：

### 1. 基础信息

在 `index.html` 中替换：

- 姓名
- 简介
- 当前学校 / 公司 / 实验室
- 研究方向
- 邮箱
- GitHub / Scholar / ORCID / CV 链接

### 2. 头像

将你的头像放到 `assets/` 目录下，然后把：

`assets/avatar-placeholder.svg`

替换成你的图片路径，例如：

`assets/profile.jpg`

### 3. 论文与项目

建议为每篇论文补充：

- Paper
- Code
- BibTeX
- Slides
- Dataset

如果你有多个项目，也建议在 `Projects` 板块中加入仓库链接或 Demo 链接。

## 本地预览

直接用浏览器打开 `index.html` 即可。

## 发布到 GitHub Pages

### 用户主页仓库

如果仓库名是：

`<your-github-username>.github.io`

那么站点地址通常就是：

`https://<your-github-username>.github.io/`

### 项目主页仓库

如果仓库名是普通项目名，例如：

`homepage`

那么站点地址通常是：

`https://<your-github-username>.github.io/homepage/`

## GitHub 设置步骤

1. 创建 GitHub 仓库
2. 将当前项目推送到 `main` 分支
3. 打开仓库的 `Settings -> Pages`
4. 将 `Source` 设置为 `GitHub Actions`
5. push 后等待 Actions 自动部署完成

## 后续推荐增强

你下一步可以继续扩展成：

- 中英双语主页
- 多页面结构（论文页 / 项目页 / 博客页）
- 简历 PDF 下载
- 自定义域名绑定
- 更完整的论文筛选与分类展示
