# NOAHANNA 博客 · Ruri

本仓库维护 Hugo 博客 https://blog.noahanna.online/。M1 开发分支 `feat/ruri-theme` 基于远端 main 的 `100891060dc7ab41de5f73755bcfb6fb3d3020bc`，使用 Ruri 原生冬季浅色皮肤。预览阶段由用户确认后再推进正式发布。

## 环境与启动

已验证版本：

- Hugo Extended 0.162.1
- Dart Sass 1.97.1（Hugo 使用 Dart Sass 编译主题 SCSS）
- Node.js 24.19.0 / npm 11.17.0
- Pagefind 1.6.0（package-lock.json 固定）
- Ruri v1.0.1 / `953b4feb174d77798acb6721adda66c770089007`（Git submodule）

将 Hugo 和 Dart Sass 的可执行文件所在目录加入 PATH。首次获取本仓库或切换到本分支后，在仓库根目录运行：

```powershell
git submodule update --init --recursive
npm ci
hugo version
sass --version
npm run preview
```

浏览器访问 http://127.0.0.1:1313/。预览同时生成 Hugo 静态页面和 Pagefind 索引，通过仅监听本机回环地址的 Node HTTP 服务提供访问。按 Ctrl+C 停止，修改内容或配置后重新运行命令。仅构建部署静态文件时运行：

```powershell
npm run build
```

构建输出在 `public/`，其中 `public/pagefind/` 是实际搜索索引。正式部署工作流已经准备好固定 Hugo 与 Pagefind 构建步骤，其正式发布及原主题定时更新工作流的清理留待 M4 确认。

## 维护内容

| 内容 | 位置 |
| --- | --- |
| Markdown 文章与原图 | `content/post/`（保持现有目录、slug、日期及路由） |
| 站名、语言、基础 URL | `config/_default/config.toml` 与 `languages.toml` |
| 作者、导航、冬季皮肤、壁纸、语录、首页分类、音乐 | `config/_default/params.yaml` |
| 头像 / favicon | `static/avatar/avatar.png` 与 `static/images/favicon.png`（沿用原有 assets/img 图片） |
| 暂用壁纸与分类封面 | `static/images/*-placeholder.svg` |
| 友链 | `data/friends1.yml`、`content/page/links/index.md` |
| 碎碎念 | `content/moments/index.md`（尚未接入服务） |
| 站点级兼容覆盖 | `layouts/` |

首页语录可在 `ruri.quotes` 中填写多个真实条目，例如以下配置结构（示例字段需填入用户认可的文本）。

```yaml
ruri:
  quotes:
    - text: "填写自己的语录"
      source: ""
```

未配置时使用已有简介作为静态回退，每次加载首页后仅随机选择一次。壁纸通过 `banner` 指定，默认封面通过 `cover` 指定。在 `home_categories.content` 中通过目录前缀 `paths` 配置真实文章集合，暂用现有九个技术目录作为技术笔记入口，生活随笔尚无内容。页面保留原有 taxonomy 与文章元数据。

音乐播放器使用主题原生 `player` 配置，曲目未提供，当前关闭。Waline 关闭，碎碎念显示真实未接入状态。后续由用户确认服务与服务端权限模型。

## M1 验证

- 对比迁移前和迁移后的 Hugo 文章元数据列表，70 个 Markdown 文件、68 篇发布文章、2 篇草稿的 permalink 均一致。
- 迁移前构建产生的 167 个文章、分类和标签 HTML 路径逐项存在。归档、友链、搜索、RSS、碎碎念及分类入口在本地完成 HTTP 验证。
- `content/post/` 相对基线无 Git 差异。
- Hugo + Pagefind 构建成功；Pagefind 索引基于实际内容。桌面及 390px 移动端浏览器检查通过，主页搜索 LangGraph 返回实际文章。真实技术文章包含 64 个代码工具栏，复制到剪贴板成功；历史数学示例成功显示了 3 处 KaTeX 公式。临时独立样本验证了 Mermaid SVG 渲染以及两条可配置语录的随机显示。桌面、手机的主页和技术文章均通过实际浏览器检查。
- 旧 Stack 基线可用同一 Hugo 构建，存在旧主题搜索、归档和 taxonomy 模板相关警告。迁移后的构建无这些警告。
- 原有 Hugo 示例文章包含外部视频和数学 CDN；相关服务可用性取决于网络。最终素材、歌单、语录、生活随笔及碎碎念后端待后续确认。

如需更新主题，先在开发分支验证新标签和所有站点覆盖，再提交 Git 子模块指针。生产部署必须经过用户确认。
