# 2026-11-29 wiki 头脚同步主站极光玻璃主题

- **状态**：已完成（已生成 dist/ 并随本次 push master 部署；发布后校验：4 页导航块被 refresh_nav_blocks 正确重写为 site-nav 结构、wiki-shell v=3 引用齐全）
- **目标**：用户反馈「几个 wiki 页面底部和头部的样式还没同步」——4 个 wiki 页（dist/wiki/*.html）的头/脚还是旧 ws-header/ws-footer 体系（wiki-shell.css 内置），换成本次主题改造后的主站极光玻璃结构（site-header + footer-shell），wiki 内容区不动。
- **改动**：
  - app/assets/wiki-shell.css — 删除第 3 节公共头部（ws-header/ws-brand/ws-nav/ws-drop/ws-theme）、第 4 节公共页脚（ws-footer/ws-wordmark/ws-foot-*）、第 6 节头部窄屏响应式、`--ws-h` 变量与 nav_items 时代的 5.1/5.2 偏移段；新增「主站全局基样式还原」段（h1—h4 字重/行高还原为 UA 观感、.btn 光泽伪元素中和）与新版 5.1（agent：sidebar sticky 化偏移 + footer-shell 300px 偏移）/5.2（git：工具条类名 .site-header→.git-bar、#themeBtn 隐藏保留、footer-shell 描边）；doc 段 doc-side 由 fixed 改 sticky（top:0 height:100vh）并新增 .doc-wrap flex 容器、doc-main 改 flex:1 去 margin-left、820 断点抽屉态切回 fixed、doc-bar/doc-sec 的 --ws-h 偏移归零（scroll-margin-top 64px）
  - dist/wiki/architecture.html — 头/脚块整体换主站结构（bg-grid + aurora-orb×2 + site-header + footer-shell 三行菜单 + site-footer）；head 补主站 favicon、双 theme-color meta、style.css、main.js（defer），wiki-shell 升 v=3；页尾脚本删除 setTheme/ws-theme/ws-drop 段（主题与下拉交 main.js），保留 doc-side 高亮/抽屉逻辑；aside+main 包进 .doc-wrap
  - dist/wiki/models.html — 同 architecture（结构与原文逐字同构，同样四处替换）
  - dist/wiki/git.html — ws-header/ws-footer 块同上替换；页面自带 GitWiki 工具条类名 .site-header→.git-bar（HTML + 内联 CSS 88/589/604 行，避免与主站 site-header 撞名被 style.css 污染）；head 重排（wiki-fonts 去重、fonts.css/style.css/wiki-shell?v=3/main.js 移到内联 style 之前，内联样式保持最高优先级）；页内主题体系 gitwiki:theme 删除（初始化覆盖 + #themeBtn 监听），统一走主站 cy-theme；尾脚本 ws-theme/ws-drop 段删除
  - dist/wiki/ai-agent-wiki.html — ws-header/ws-footer 块同上替换（ws-theme 随块消失）；head 重排（style.css/wiki-shell?v=3 在内联 style 之前，内联 :root 色板保持生效），内联 style 开头补 `.wiki--agent p{margin:0}` 还原段；布局 sticky 化：.layout 加 align-items:flex-start、.sidebar fixed→sticky(top:0 height:100vh)、.main 删 margin-left、≤900px 抽屉态切回 fixed；尾脚本 ws-theme/ws-drop 段删除
  - app/lib/publish.php — refresh_nav_blocks() wiki 循环的正则从 ws-nav 改为 site-nav，重写改用 nav_items_site('../')（生成 ../ 前缀链接）；nav_items_wiki() 无调用方，删除；$statics 改 [root, active] 数组解构形式
- **验证**：`php -l app/lib/publish.php` → 无语法错误；wiki-shell.css 花括号 120/120 配对；grep 4 页 → ws-header/ws-nav/ws-footer/ws-theme/ws-drop 零残留、site-header/footer-shell/data-theme-toggle/main.js 各 4/4 齐全、doc-wrap 仅 doc 型两页各 2 处；Python 标签配对检查 4 页 div/header/nav/aside/main/footer/ul/li/section 全平衡 → OK。未跑浏览器实机验证。
- **遗留**：①静态模板无 ?v= 缓存参数（既有问题），4 页 HTML 本次已入库新版，老访客需强刷；②git.html 的 THEME_KEY 常量定义残留未删（无引用无副作用）；③agent 页 --accent-2 色值随加载顺序调整回到其内联定义 #bd5a3d（原被 wiki-shell 别名盖成 #c2674c），与原设计更一致，视觉几乎无差；④wiki-shell 与页面内联的加载顺序已按页调整（git/agent 页 wiki-shell 在内联前、doc 两页维持原序），后续改 wiki 页 CSS 时注意这一顺序约定。
- **风险**：①未实机验证——最大不确定点是 4 页内容区样式在引入主站 style.css 后的渗透细节（已按特异性/加载顺序逐类推演并加还原段，但颜色/间距的细微变化需构建后目检明暗两主题）；②agent/git 页侧栏 sticky 化改变了滚动行为实现路径（fixed→sticky），移动端抽屉态已分别适配，需手机端复核；③git 页 tailwind.browser.js 与主站 style.css 共存未深查（tailwind preflight 若有全局 reset 会叠加，本次未动该页 tailwind 引用）。

## wiki 布局回归诊断与 assets 缓存破坏

- **状态**：已完成（本地修复完毕，待构建推送后线上生效）
- **目标**：推送 853b014 后用户报告两个线上问题——agent 页「左侧目录栏顶到搜索栏」、git 页「完全错位」。诊断根源并修复，防止复发。
- **改动**：
  - 诊断：Chrome headless（无缓存全新 profile）对本地 dist 与线上 weget.site 各截 git/agent 页首屏——**均渲染正常**（三栏结构完整、主站页头正常占位）；而用户截图里 agent 页无主站页头、侧栏从 y=0 开始。结论：用户浏览器/GitHub Pages CDN（Fastly，assets max-age=600）缓存了旧版 style.css——旧版没有 site-header/footer-shell 类，新 HTML 引旧 CSS → 主站头渲染不出。根因是静态模板与 wiki 页的 assets 引用无版本参数（动态页 render.php 本就有 mtime 版本号，静态页一直漏着）。
  - app/lib/publish.php — 新增 inject_asset_versions()：写盘时把 `assets/style.css|main.js|fonts.css`（兼容 `../` 前缀、已带 `?v=` 的负向断言跳过）统一注入各自 filemtime 版本号；挂在 write_out() 开头，静态模板 3 页与全部动态生成页一次性覆盖（render.php 已带 ?v= 的引用不受影响，fonts.css 顺带获得自动失效）
  - dist/wiki/ai-agent-wiki.html / architecture.html / git.html / models.html — 各 3 处 `../assets/style.css|main.js|fonts.css` 手工加 `?v=20261129`（wiki 页是 dist 原地维护的源文件，不走 write_out，版本号手工维护；wiki-shell.css?v=3 本次内容未变不动）
- **验证**：`php -l app/lib/publish.php` → 无语法错误；临时单测脚本 6 组样例（无版本/带 ../ 前缀/已带 ?v=/wiki-shell 不误伤）→ 全部符合预期；带版本 URL 经本地静态服务器访问 → 200；headless 重截修复后 git 页 → 渲染与修复前一致（截图尺寸相近）。遗留现场：诊断截图在 ai_temp/shots/（git-top/agent-top/git-live/git-scrolled/git-after.png，git-scrolled 因 file:// 嵌 http:// iframe 跨源滚动被拦，实为首屏）。
- **遗留**：①wiki 页版本号是手工硬编码，今后改主站 style.css/main.js 后要让 wiki 4 页的 `?v=` 跟着 bump（或改天把 wiki 页也纳入发布注入，但需解决「写回源文件导致版本号卡死」问题）；②本次 wiki 4 页 HTML 与 publish.php 修改需随下次构建一并推送，推送后 10 分钟 CDN 窗口内仍可能有个别边缘节点新旧混搭（版本号机制从下次部署起根治）；③用户当前浏览器需强刷（Ctrl+F5）一次拿到新版 wiki 页 HTML。
- **风险**：无新增——注入正则限定 assets 下三个文件名，对 sitemap/feed/robots 与带参引用均无副作用（单测覆盖）。
