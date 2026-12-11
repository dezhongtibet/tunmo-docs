# v1 模块与迁移

QGIS 与 GeoPandas 已改由插件提供。tunmo-module 只管理这台机器上已经装好的 v1 模块；用过 v1 的身份用 plugin migrate 迁到插件。

## 现在的情况

<p>QGIS 与 GeoPandas 原来是 v1 可选模块 <code>qgis</code>、<code>geopandas</code>（扩展 <code>com.tunmo.tools.qgis</code>、<code>com.tunmo.tools.geopandas</code>），由 <code>tunmo-module</code> 计划、下载和启用。现在改由 MCP 插件 <code>cn.tunmo.tools.qgis</code>、<code>cn.tunmo.tools.geopandas</code> 提供。发行不再带 <code>optional-extensions/</code> 与 <code>resources/optional-modules.json</code>，<code>tunmo-module</code> 也不能再下载模块。</p><dl><dt>没有装过 v1 的机器</dt><dd>不需要本页。按 <a href="qgis.md">QGIS</a> 与 <a href="geopandas.md">GeoPandas</a> 页面从插件索引添加插件。</dd><dt>装过 v1 的机器</dt><dd>v1 模块保留在原处，迁移之前已启用的 v1 模块照常提供工具。每个身份用 <code>plugin migrate</code> 迁移一次；<code>tunmo-module</code> 仍可查看和管理已装的模块。</dd></dl>

## 查看已装的 v1 模块

<pre><code class="language-bash">node apps/agent/bin/tunmo-module.mjs list
node apps/agent/bin/tunmo-module.mjs status qgis
node apps/agent/bin/tunmo-module.mjs status geopandas</code></pre><p>发行里没有 v1 模块的定义，<code>tunmo-module</code> 按这台机器上的用户级安装记录补出 QGIS、GeoPandas 的定义。没有装过 v1 的机器上，<code>status</code> 输出的 <code>modules</code> 为空，对模块的其他操作报 <code>ModuleNotFound</code>。list 与 status 只读本机状态，不联网。</p><p>任一身份迁移之后，v1 在这台机器上停用：<code>status</code> 显示 <code>enabled: false</code>、<code>state: "disabled"</code>。迁移进行中，<code>operation.action</code> 可能是 <code>migrate</code>。</p>

## 迁到插件

<p>迁移按身份进行。身份参数是 <code>--account-key</code>（32 位小写十六进制）或 <code>--guest-session-id</code>（UUID v4），二者只能给一个。先取计划，向用户展示并取得同意后再确认：</p><pre><code class="language-bash">node apps/agent/bin/tunmo-extension.mjs plugin migrate qgis --account-key ACCOUNT_KEY
# 展示计划并取得用户确认，将 PLAN_ID 替换为返回的 planId
node apps/agent/bin/tunmo-extension.mjs plugin migrate qgis --account-key ACCOUNT_KEY --confirm PLAN_ID</code></pre><p>迁移 GeoPandas 时把 <code>qgis</code> 换成 <code>geopandas</code>。不带 <code>--confirm</code> 时只给计划：不需要迁移时返回 <code>needed: false</code>，<code>reason</code> 是 <code>migrated</code>（这个身份已经迁移）、<code>v1-disabled</code> 或 <code>v1-not-installed</code>；需要迁移时返回 <code>needed: true</code>、<code>planId</code>、<code>plan</code> 与插件的审阅结果 <code>review</code>。计划一小时内有效。</p><p><code>plan.runtime.action</code> 说明是否要下载：</p><dl><dt>reuse</dt><dd>v1 已装的 Runtime 仍列在插件的签名 Catalog 中，插件在本机能用（不必是最新的条目）。确认时链接（跨卷时复制）到插件的共用目录，不下载。</dd><dt>shared</dt><dd>插件的共用目录已有可用的 Runtime（别的身份迁移过，或插件自己装过），不下载。</dd><dt>download</dt><dd>插件第一次准备运行环境时自己下载，下载前另行征得用户同意。联网时 <code>catalog.downloadBytes</code> 给出下载大小。</dd></dl><p>确认后，插件加入这个身份并启用（身份已经自己添加过时，保留原来的版本与启停）。第一个迁移的身份写下迁移记录，并在这台机器上停用 v1；其他身份之后照样可以迁移，迁移之前没有 GIS 工具。v1 的安装记录、Runtime 与下载缓存都保留。结果的 <code>restartSession</code> 为 <code>true</code> 时，为这个身份新开会话。</p><aside class="note"><strong>使用提示</strong><p>只有计划阶段联网（插件索引、插件归档与 Runtime Catalog）。加 <code>--offline</code> 时只用本机缓存，缺少内容时报 <code>DataTransferDenied</code>。<code>reuse</code> 要逐个文件链接，再读一遍全部文件核对摘要；QGIS 可能需要几分钟，期间没有进度输出。任何一步失败都停在原处，重新取计划并确认即从中断处继续。</p></aside>

## 已装 v1 模块的日常操作

<p>以下命令只对这台机器上已装的 v1 模块有效，都不下载。按当前需求选择一个执行：</p><dl><dt><code>node apps/agent/bin/tunmo-module.mjs disable qgis</code></dt><dd>停用模块并请求结束其 Worker，保留 Runtime。</dd><dt><code>node apps/agent/bin/tunmo-module.mjs enable qgis</code></dt><dd>重新启用已装、本机 Runtime 完好的模块，不需要 <code>--confirm</code>。</dd><dt><code>node apps/agent/bin/tunmo-module.mjs check qgis</code></dt><dd>检查已装 Runtime 的内容和健康状态。</dd><dt><code>node apps/agent/bin/tunmo-module.mjs cancel qgis</code></dt><dd>请求取消正在进行的管理操作，再等待原命令退出并查询状态。</dd><dt><code>node apps/agent/bin/tunmo-module.mjs rollback qgis</code></dt><dd>切换到上一成功绑定；必须存在可用的 previous 版本。</dd><dt><code>node apps/agent/bin/tunmo-module.mjs uninstall qgis</code></dt><dd>卸载模块并尝试回收相关制品。工作区、会话、持久产物和下载缓存保留，共享或被租约占用的 Runtime 不会立即回收。迁移时链接或复制给插件的 Runtime 不受影响。</dd></dl><p><code>plan</code>、<code>update</code>、<code>repair</code> 需要下载定义，现在报 <code>ModuleNotFound</code>。v1 模块不再更新，新版本由插件提供。</p><p>要回到 v1：先对这个身份停用或移除插件（<code>plugin disable</code> 或 <code>plugin remove</code>），再重新启用 v1 模块。本机 Runtime 完好时不下载：</p><pre><code class="language-bash">node apps/agent/bin/tunmo-extension.mjs plugin disable cn.tunmo.tools.qgis --account-key ACCOUNT_KEY
node apps/agent/bin/tunmo-module.mjs enable qgis</code></pre>

## 输出与停用

<p>业务操作成功时 stdout 返回一个 JSON 对象；<code>help</code> 返回帮助文本。加 <code>--events</code> 后 stderr 发送 <code>module-progress</code> JSONL。失败时 stderr 输出一行 <code>module-error</code>，退出码为 1。</p><p>停用会撤销旧快照的执行权限并停止模块 Worker，但停止请求不等于进程已经退出。若返回 <code>workersStopped: false</code> 或 <code>state: stopping</code>，继续查询状态。重新启用或回滚后需新建会话，旧快照不会恢复执行权限。</p><dl><dt>enabled 与 available</dt><dd>前者表示启用策略，后者表示资源可用性；二者独立。</dd><dt>health</dt><dd>最近一次检查结果，不代表每次 status 都完整扫描文件。</dd><dt>restartSession</dt><dd>为 true 时创建新 Agent 会话；reload 不重建受管快照。</dd></dl>

## 内容依据

- `apps/agent/bin/tunmo-module.mjs`
- `apps/agent/src/commands/module-cli.ts`
- `packages/plugins/src/migration/module-definitions.ts`
- `packages/plugins/src/migration/module-migration.ts`
- `packages/extension-host/src/modules/service.ts`
- `packages/extension-host/src/modules/plans.ts`
- `packages/extension-host/src/modules/status.ts`
- `docs/optional-module-management.md`
- `docs/adr/0025-v1-gis-modules-migrate-to-plugins.md`
- `docs/plugin-platform-work-changes.md`
