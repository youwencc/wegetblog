# AGENTS.md — 项目约定

## 项目概述

个人技术博客：后台 PHP 8.2 + MySQL（无框架、无 composer），前台为纯静态 HTML/CSS/JS（无构建、单份 CSS/JS）。内容存数据库，由 `app/lib/publish.php` 的 `publish_site()` 生成整站 `dist/` 并随代码提交；GitHub Pages 直接发布 `dist/`（`.github/workflows/deploy-pages.yml`，push master 触发，只上传该目录）。部署与写作流程见 `docs/DEPLOY.md`。

## 目录地图

- `app/` → PHP 后端：`lib/` 按域平铺（bootstrap/content/settings/render/publish/install）、`templates/`、`assets/`（style.css、main.js、wiki-shell.css、demos/、uploads/）；不放前台页面
- `app/config.php` → 本机数据库配置（模板 `app/config.example.php` 复制后填 db 段），已 gitignore 不入库
- `app/content/` → `seed.json` 种子数据，`install.php` / `render-preview.php` 依赖
- `app/storage/` → 预留空目录，全仓库无引用；勿往里放东西
- `public/` → 虚拟主机 Web 根：`admin.php` 后台、一次性 `install.php`（上线后删除）
- `dist/` → 发布产物（整站静态页 + sitemap/feed），Pages 部署源；只生成不手改。例外：`dist/wiki/*.html` 4 页是原地维护的源文件（不走 publish 注入管线，改动后需手工 bump 引用里的 `?v=`）
- `tools/` → 命令行 PHP/Node 脚本（自检/导入导出/发布/预览/改密），从仓库根运行
- `posts/`、`intro/` → 重构前手写静态页留档（`publish_site()` 会把 `posts/` 原样复制进 dist）；不作新内容入口
- `assets/` → 旧版共享静态资源留档，构建不使用（构建源是 `app/assets/`）；不新增
- `docs/` → 项目文档与任务台账（`docs/DEPLOY.md`、`docs/task/<YYYY-MM-DD>.md`）
- `tmp/` → 本机临时文件（已 gitignore）：验证脚本、待导入 JSON、中间产物；任务结束可整目录清空
- `ai_temp/` → AI 临时文件与中间产物；只入暂存物，正式交付一律不放这里
- `Aitemp/` → 旧 AI 临时产物目录（已 gitignore），仅存历史残留，不再新增
- `.github/workflows/` → Pages 部署工作流，push master 只发布仓库里的 `dist/`

## 常用命令

命令均在仓库根执行；除 `tools/render-preview.php`、`tools/extract-seed.mjs` 外都需要 `app/config.php` 连好数据库。本机 PHP 安装于 `D:\phpstudy_pro\Extensions\php\php8.2.9nts`（本机路径，不在仓库内）；`php` 不在 PATH 时，把下面命令里的 `php` 换成该全路径。

```bash
php tools/selftest.php                # 全流程自检（建表/导入/CRUD/发布，会清空并重写测试库数据）
php tools/publish.php                 # 命令行生成静态站到 dist/
php tools/posts-import.php ai_temp/batch.json            # 批量导入文章并自动发布；--force 覆盖同 slug，--no-publish 只入库
php tools/posts-export.php            # 文章导出 JSON（备份 / 复用）；可加 slug/status 过滤参数
php tools/render-preview.php .preview-dist        # 无数据库，用 seed.json 渲染预览站
php tools/password.php "新密码"       # 生成后台密码哈希
php tools/reset-password.php "新密码" "新用户名"   # 直接重置后台账号（写库）
php tools/seed-services-dev.php        # 一次性脚本：上架 3 个开发类服务（写库，需数据库）
php tools/seed-services-remote.php     # 一次性脚本：批量上架 10 个远程维护服务（写库，需数据库）
node tools/extract-seed.mjs           # 从旧静态页提取种子（维护用）
php -S 127.0.0.1:8080 -t public       # 本地后台 /admin.php
php -S 127.0.0.1:8081 -t dist         # 本地前台预览 dist/
```

改 PHP 后快速语法检查：`php -l app/lib/content.php`（其余文件同理）。项目无构建系统与单测，`tools/selftest.php` 就是全量检查。

## 代码约定

- 风格：PHP 文件 `declare(strict_types=1)`、4 空格缩进、函数 snake_case；`app/lib/` 平铺按域拆文件；前台 CSS/JS 各一个文件，不拆分、无构建。
- 错误处理：保存类函数返回 `[bool, string]`（成败标志 + 用户可读消息）；唯一键冲突捕获 PDOException `23000` 转友好提示，其余错误原样带出。
- 安全与内容：表单全走 CSRF 校验（`bootstrap.php`）；slug 限定 `[a-z0-9-]`；作品 `mark_key` 走白名单；后台密码 `password_hash`。
- slug 约定：留空自动生成为「前缀 + 递增数字」（`slug_fallback()`，如 `svc-1`、`post-2`）；服务商品 slug 用简短英文缩写（如 `web-dev`、`blog-site`），封面文件名 `cov-{slug}.svg` 与 slug 对齐——改 slug 必须同步改封面文件名与两个 seed 脚本。
- 文章正文 HTML：每个 `<h2>` 必须带 `id`（右侧目录自动生成）；作品「参数表」一行一条 `名称 | 内容`、「要点」每行一条（列表只展示前三条）。
- 服务模块：表 `services`，后台「服务」视图管理；图片上传只收 `assets/uploads/services/` 相对路径（`service_image_path` 白名单）；收款码 / 客服号全局共用，存 settings `pay` 组与 contact；`migrate_nav_services()` 会在发布 / 进服务后台时给老库补「服务」导航项。
- 数据库迁移：改表结构改 `app/schema.sql` 并在 `app/lib/install.php` 加迁移分支，不写独立迁移脚本。
- 内容复用通道：AI 写文章走 `tools/posts-import.php`（JSON 驱动），导出复用走 `tools/posts-export.php`。
- 静态页资产版本：`app/lib/publish.php` 写盘时经 `inject_asset_versions()` 给 style.css/main.js/fonts.css 引用自动注入 mtime 版本号；不走此通道需手工 bump `?v=` 的还有 `dist/works/*.html` 里的作品演示 iframe 引用（demo 源在 `app/assets/demos/`，发布时复制进 `dist/assets/demos/`）。
- 目录卫生：新文件先查上方目录地图，地图没覆盖时看相邻同类文件的归属，不堆仓库根；临时/验证脚本、日志、导出数据、中间产物一律进 `tmp/` 或 `ai_temp/`（均已 gitignore），收尾只交代这两目录之外的新增文件；构建产物只进 `dist/`（构建系统输出）；文件命名跟随既有风格（小写连字符），路径只用 ASCII；删除或移动文件时同步清理旧引用。

## 工作纪律

1. **先合并，再生成**：生成或更新 AGENTS.md 前，先读仓库已有的 AI 约定（`.cursor/rules/**`、`.cursorrules`、`CLAUDE.md`、`.github/copilot-instructions.md`、`.windsurfrules`、`GEMINI.md`），逐条保留后合并，不得整篇覆盖。冲突裁决顺序：用户当前指令 > 仓库既有约定 > 本模板，取舍写进文件。AGENTS.md 目标 ≤120 行，放不下的挪到 `docs/` 并在约定里留一行指针。
2. **台账默认一天一个文件，防碎片**（2026-12-02 用户定规，替代「一律按任务名拆文件」的旧口径）：默认写进当日 `docs/task/<YYYY-MM-DD>.md` 追加 `## 任务名` 小节（任务名 = 一眼能看出做了什么的短语；字段规范见第 3 条）；仅当「当日文件已超 500 行 / 跨 ≥3 个模块的大专项 / 跨天持续」之一时才另建 `docs/task/<YYYY-MM-DD>-<任务名>.md`（文件名与 H1 均带任务名）。**不再为单个短任务新建独立文件**——同日多个小任务一律并入当日文件。不写——问答、查资料、单文件小修（≤20 行且不需要重新构建）。程序自动生成的任务台账与同一判据。**收尾必记台账**：凡触发「追加」档的任务，收尾前先写/补台账小节再宣布完成；状态必须落笔枚举（进行中/已完成/阻塞/废弃）——完成的必须过验证（命令 → 结果），进行中的写清剩余步骤。
3. **记录只有六个字段**：状态、目标、改动、验证、遗留、风险。顺序固定，缺项写「无」。状态用枚举：进行中 / 已完成 / 阻塞 / 废弃（原因放括号）。「改动」一行一个文件，写清路径与做了什么。
4. **收尾交三样证据**：命令 `→` 结果（错误数 / 通过数 / 耗时）；构建给产物路径与时间戳；UI 给截图绝对路径。没跑就写「未跑」，不写「应该没问题」。临时/验证产物放 `ai_temp/`（约定的 AI 临时目录，可随时整目录清空，无需逐个交代）；要长期保留的结果移出该目录放进正式位置，并在收尾说明去处。
5. **踩过的环境坑写回约定**：内存与并发上限、端口占用、只读与生成目录、代理镜像、日志落点等环境事实，一条一行写进对应小节（构建类坑归构建小节，其余归「注意事项」），只写踩过的，不写通用最佳实践；日志等中间产物不落仓库根目录，合法落点由项目在约定中写明。

## 注意事项

- 本仓库 .gitignore 与其注释相反：`*.php`、`*.sql`、`tools/` 实际被忽略（「只排除机密」是意图注释，非现状），改 PHP 源码后需 `git add -f` 才能入库；`tools/` 内改动本就被忽略、无需 add。README「源码入库」表述已过时，以 .gitignore 为准。
- `dist/` 故意不进 .gitignore：它是 Pages 唯一部署源，别把它加进忽略规则，也别手改。
- 本地预览要同时起两个内置服务器：8080 挂 `public/`（后台）、8081 挂 `dist/`（前台）；无数据库时只跑 `tools/render-preview.php`。
- 内容改动只在数据库与 `dist/` 生效；`posts/`、`intro/` 是旧版留档，别往里加新文章。
- 后台保存 / 删除内容后自动重新生成静态站（`app/lib/publish.php` 的 `publish_after_save()`，只挂后台 Web 动作，CLI 工具不触发）；上线仍需手动 commit + push（不走自动部署管线）。
- `tools/posts-import.php` 首参是 JSON 文件路径（相对仓库根），传目录会退出码 1；导入成功才自动发布，失败只入库不发布。
- 改 `app/assets/` 的 style.css/main.js 后，要 bump `dist/wiki/*.html` 引用里的 `?v=`（wiki 页版本号手工维护）：2026-11-29 线上 git/agent 页错位即因用户端 CDN 缓存了旧 CSS。
- GitHub Pages 走 Fastly，assets 缓存 max-age=600：推送后 10 分钟内边缘节点新旧混搭属正常；本地复核需强刷（Ctrl+F5）。
- wiki 页 CSS 加载顺序约定：git/agent 页 wiki-shell.css 在页内内联 style 之前、doc 型两页（architecture/models）在内联之后；改 wiki 页样式时先核对各页当前顺序，勿随意重排。
- 主站页头模板改动（`app/lib/render.php`、`app/templates/static/*.html`）后必须跑 `php tools/publish.php` 重新生成 `dist/`，否则线上 HTML 仍是旧结构（2026-11-30 主题图标空白即此因）；wiki 4 页头部是主站模板的同构手工拷贝、发布管线不覆盖，主站头部结构变更时要手工同步到这 4 页。
- 禁止用 PowerShell `Set-Content` / `Get-Content` 重写含中文的 UTF-8 文件（含 wiki 4 页）：中文 Windows 默认按 GBK 读写，多字节尾字节会与后续字符配对吞成 `?`（2026-12-06 wiki 4 页约 5100 处中文被吞、且损坏已被 commit，`git checkout --` 无效，靠 `git show <旧提交>` 才恢复）。批量改文本一律用 Python `read_bytes/write_bytes` 或 PHP，改后做解码校验（替换符计数=0）。
- 本机 `tools/selftest.php` 会 `DELETE` posts / works 后重灌 seed，config.php 若指向真实库（wegetblog）会真清数据——跑之前先确认库指向，2026-12-02 曾误跑，靠 `tmp/seed.before-erp.json` 与 dist 复核才确认无损失。
- `settings_save_form()` 是全字段覆盖式设计：只传部分字段会把 nav/footer/logbook/seo/contact 清空——CLI/测试调它必须传全量字段；站点设置的原始值可从清空前发布的 dist 页面逆向（nav→页头 nav、footer→main-menu、logbook→首页 Logbook 段、contact→about 页 mailto/github）。

<!-- AGENTS.md 由 /init 更新于 2026-12-02 -->
