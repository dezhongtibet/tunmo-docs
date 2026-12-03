# GeoPandas 矢量分析

> 文档版本：v0.3.0

GeoPandas 插件提供矢量数据检查、空间连接、格式转换、受控脚本与当前会话任务 Python，使用独立于 QGIS 的运行环境。

## 开始前

<p>GeoPandas 由 MCP 插件 <code>cn.tunmo.tools.geopandas</code> 提供，与 QGIS 插件相互独立，添加一个不会添加另一个。添加、启停与更新的做法同 <a href="qgis.md">QGIS</a>，把插件 id 换成 <code>cn.tunmo.tools.geopandas</code>：</p><pre><code class="language-bash">node apps/agent/bin/tunmo-extension.mjs plugin review cn.tunmo.tools.geopandas --from-index --account-key ACCOUNT_KEY
# 展示审阅结果并取得用户确认，将 DIGEST 替换为返回的 digest
node apps/agent/bin/tunmo-extension.mjs plugin add cn.tunmo.tools.geopandas --from-index --confirm DIGEST --account-key ACCOUNT_KEY</code></pre><p>添加后，启动 Agent 时带同一个身份参数并新开会话。运行环境同样由插件服务准备：<code>runtime_status</code> 的 <code>state</code> 为 <code>missing</code> 时调用 <code>prepare_runtime</code>，用户同意计划后才下载。运行环境装在 <code>~/.tunmo/agent/plugin-shared/cn.tunmo.tools.geopandas/</code>，各身份共用；下载大小以计划为准，写作时约 0.4–0.7 GB。</p><aside class="note"><strong>使用提示</strong><p>这台机器装过 v1 模块 <code>geopandas</code> 时，改用 <code>plugin migrate geopandas</code>，见 <a href="modules.md">v1 模块与迁移</a>。</p></aside>

## 十个工具

<p>服务 <code>geopandas</code> 以 <code>direct</code> 方式暴露工具，全名是 <code>mcp__cn_tunmo_tools_geopandas__geopandas__&lt;tool&gt;</code>，下面只写短名。与 v1 相比，名字去掉了 <code>geopandas_</code> 前缀，参数沿用 v1。</p><dl><dt>runtime_status</dt><dd>查询运行环境是否已装好；装好时 <code>details</code> 报告 CPython、GeoPandas、GDAL、GEOS、PROJ 等版本。</dd><dt>prepare_runtime</dt><dd>给出下载计划，或带 <code>confirm</code> 下载并安装。</dd><dt>inspect_dataset</dt><dd>source、可选 layer，检查矢量数据、CRS、字段与范围。</dd><dt>read_file</dt><dd>source、可选 layer / max_rows（0–100），返回有界预览。</dd><dt>buffer</dt><dd>input、distance，可选 layer / dissolve / output；要求投影 CRS，拒绝经纬度距离。</dd><dt>reproject</dt><dd>input、target_crs，可选 layer / output。</dd><dt>spatial_join</dt><dd>input、overlay，同 CRS；how 为 left/right/inner，可指定 op 与 output。</dd><dt>write_file</dt><dd>input、output，可选 layer，输出 GeoJSON 或 GeoPackage。</dd><dt>run_script</dt><dd>code，可选 input / output，组合受控数据操作。</dd><dt>execute_python</dt><dd>script 与可选 params，在插件 Runtime 中执行当前 workspace 的任务 Python。</dd></dl>

## 受控脚本

<p>支持赋值、JSON 常量与列表/字典，以及 read、write、summarize、len、buffer、reproject、spatial_join、head。数据框仅开放 to_crs、head、copy。</p><pre><code class="language-python">gdf = read(&quot;projected-points.gpkg&quot;)
gdf = buffer(gdf, 100)
write(gdf, &quot;buffer.gpkg&quot;)
result = summarize(gdf)</code></pre><p>示例输入需具有适当的投影 CRS。代码传给 run_script 的 code 参数，不在系统 Python 中运行。</p><aside class="note"><strong>使用提示</strong><p>这是明确的 Python 语法子集，不是完整 Python 沙箱。不支持 import、循环、任意属性、网络 API、pip 或通用 Python 函数。先校验整个脚本的 AST，再解释执行，不调用 eval/exec。</p></aside>

## 运行与结果

<p>GeoPandas 使用自己的独立 Runtime，不依赖 QGIS，不在工具调用时安装依赖。每次调用启动一个独立的 Worker 进程，不保留变量，最长 15 分钟。</p><p>固定工具与 <code>run_script</code> 的输入限于 workspace 内的 GeoJSON、GeoPackage、Shapefile，拒绝 URL、数据库 URI、VRT 与 workspace 之外的路径；任务 Python 使用 context 进行受校验的数据读写。结果写入 <code>.tunmo-geopandas/&lt;executionId&gt;/</code>，输出只支持 <code>.geojson</code> / <code>.gpkg</code>，不覆盖已有数据。<code>outputs</code> 给出 <code>workspacePath</code>，下一步用它作为输入。失败、取消或输出超限后的部分文件不是成功结果。</p>

## 在当前会话执行任务脚本

<p>固定工具和受控脚本无法表达需求时，在 workspace 创建 UTF-8 <code>.py</code>，定义 <code>run(context, params)</code>，通过 <code>execute_python</code> 传入 <code>script</code> 路径和可选 <code>params</code>。可使用 Runtime 已有的 GeoPandas、Shapely、pandas 等库完成融合、叠加和字段计算。</p><p><code>context.read</code>、<code>context.write</code>、<code>context.summarize</code> 和 <code>context.progress</code> 提供输入检查、GeoJSON / GeoPackage 产物登记、摘要及进度。返回普通 JSON 对象，每次调用读取新的代码快照；脚本上限 256 KiB、参数上限 64 KiB，最长执行 15 分钟。</p><p>普通 Python 具有当前用户权限，context 校验不是整个解释器的安全沙箱。仅执行获授权的任务，不修改共享 Runtime。修改脚本后可在当前会话再次调用，无需重开会话；<code>run_script</code> 的白名单保持不变。插件的 <code>geopandas</code> Skill 说明工具选择与脚本契约。</p>

## 内容依据

- `packages/plugins/resources/plugin-indexes.json`
- `apps/agent/src/commands/plugin-cli.ts`
- `packages/plugins/src/plugin-mcp.ts`
- `packages/plugins/src/plugin-names.ts`
- `docs/adr/0023-plugin-server-host-conventions.md`
- `docs/adr/0025-v1-gis-modules-migrate-to-plugins.md`
- `docs/plugin-platform-work-changes.md`
