# QGIS 空间处理

> 文档版本：v0.3.2

用 QGIS 插件检查数据、执行空间分析和 PyQGIS 任务脚本，结果写入 workspace 内可追踪的文件。

## 开始前

<p>QGIS 由 MCP 插件 <code>cn.tunmo.tools.qgis</code> 提供，发布在随发行配置的 Tunmo 签名插件索引 <code>tunmo</code> 中（<code>packages/plugins/resources/plugin-indexes.json</code>）。插件按身份添加：下面的命令都带 <code>--account-key ACCOUNT_KEY</code>（32 位小写十六进制）或 <code>--guest-session-id GUEST_ID</code>（UUID v4），启动 Agent 时也带同一个身份参数。</p><pre><code class="language-bash">node apps/agent/bin/tunmo-extension.mjs plugin search qgis --account-key ACCOUNT_KEY
node apps/agent/bin/tunmo-extension.mjs plugin review cn.tunmo.tools.qgis --from-index --account-key ACCOUNT_KEY
# 展示审阅结果并取得用户确认，将 DIGEST 替换为返回的 digest
node apps/agent/bin/tunmo-extension.mjs plugin add cn.tunmo.tools.qgis --from-index --confirm DIGEST --account-key ACCOUNT_KEY
node apps/agent/bin/tunmo-extension.mjs list --kind plugin --account-key ACCOUNT_KEY
node apps/agent/bin/tunmo-agent.mjs --session-id task-gis --cwd /absolute/workspace --account-key ACCOUNT_KEY</code></pre><p>只有 <code>search</code> 与带 <code>--from-index</code> 的 <code>review</code>、<code>add</code> 联网；归档按索引中的 SHA-256 与大小核对后才添加。<code>review</code> 与 <code>add</code> 之间内容变了时，<code>add</code> 报 <code>ConfirmationRequired</code>，需要重新展示审阅结果。添加后新开会话加载插件，插件的工具与 <code>qgis</code> Skill 随插件加载。</p><p>停用、启用或移除用 <code>plugin disable</code>、<code>plugin enable</code>、<code>plugin remove</code>，同样带身份参数。<code>search</code> 结果中的 <code>update</code> 是唯一的更新提示；更新就是对这个身份再执行一次 <code>review --from-index</code> 与 <code>add --from-index</code>。</p><aside class="note"><strong>使用提示</strong><p>这台机器装过 v1 模块 <code>qgis</code> 时，改用 <code>plugin migrate qgis</code>，见 <a href="modules.md">v1 模块与迁移</a>。已下载的 Runtime 内容相同时不重新下载。</p></aside>

## 准备运行环境

<p>QGIS Runtime 不在插件包里，插件服务启动时也不下载。工具 <code>runtime_status</code> 报告运行环境的状态；<code>state</code> 为 <code>missing</code> 时用 <code>prepare_runtime</code> 准备：</p><ol><li>不带 <code>confirm</code> 调用 <code>prepare_runtime</code>。服务取签名 Catalog，给出计划（版本、下载大小、所需磁盘、来源与 <code>planId</code>），不下载。</li><li>客户端支持 MCP 表单时，服务用表单询问用户；否则返回 <code>state: "confirmation-required"</code>，由模型把计划告诉用户。</li><li>用户同意后，带 <code>confirm</code>（计划的 <code>planId</code>）再调用一次。服务下载、按 Catalog 核对摘要、运行健康检查并安装。</li></ol><p>运行环境装在 <code>~/.tunmo/agent/plugin-shared/cn.tunmo.tools.qgis/</code>，写入后只读，所有身份共用一份。下载大小以计划为准；写作时 Windows x64 约 0.8 GB，macOS 与 Linux 约 2.8 GB，解压后 2.3–8.6 GB。Windows arm64 上没有原生条目时使用 x64 版本；没有适合本机的条目时报 <code>RuntimeIncompatible</code>。</p><p>以 <code>--offline</code> 启动时，服务得到 <code>TUNMO_OFFLINE=1</code>，不能准备运行环境（报 <code>DataTransferDenied</code>），已装的运行环境照常使用。<code>runtime_status</code> 带 <code>refresh: true</code> 时联网取 Catalog，报告可用的版本；带 <code>verify: true</code> 时重新核对已装内容的摘要。</p>

## 工具

<p>插件的 MCP 服务 <code>qgis</code> 以 <code>direct</code> 方式暴露工具：工具直接出现在模型的工具列表里，全名是 <code>mcp__cn_tunmo_tools_qgis__qgis__&lt;tool&gt;</code>，下面只写短名。与 v1 相比，名字去掉了 <code>gis_</code> 前缀，不再提供五个兼容别名，参数沿用 v1。</p><dl><dt>runtime_status</dt><dd>查询运行环境是否已装好；装好时 <code>details</code> 报告 QGIS、Python、GDAL 版本与 Providers。</dd><dt>prepare_runtime</dt><dd>给出下载计划，或带 <code>confirm</code> 下载并安装，见上一节。</dd><dt>inspect_dataset</dt><dd>使用 input 检查类型、CRS、字段、要素数或栅格尺寸。</dd><dt>list_algorithms</dt><dd>可按 provider 查询注册算法，并标出 run_algorithm 能否执行。</dd><dt>describe_algorithm</dt><dd>使用 algorithm_id 获取参数和输出定义，不执行算法。</dd><dt>buffer</dt><dd>input、distance；可选 segments、dissolve、output。距离使用输入 CRS 单位。</dd><dt>clip</dt><dd>input 与 overlay 裁剪图层，可选 output。</dd><dt>reproject</dt><dd>input 与 target_crs 转换坐标系，可选 output。</dd><dt>merge_layers</dt><dd>inputs 数组，按需指定 target_crs 和 output。</dd><dt>calculate_area</dt><dd>面 input，按需指定 field_name 与 output。WGS84 椭球面积，平方米，默认字段 area_m2。</dd><dt>run_algorithm</dt><dd>algorithm_id、受控 inputs，以及可选 outputs.OUTPUT 文件名。</dd><dt>execute_python</dt><dd>script 与可选 params，在当前会话执行 workspace 内的 PyQGIS 任务脚本，见最后一节。</dd></dl><aside class="note"><strong>使用提示</strong><p><code>run_algorithm</code> 只允许 native:buffer、native:clip、native:reprojectlayer、native:mergevectorlayers。列出算法不代表该受控工具允许执行；任务脚本可调用 Runtime 中实际存在的其他算法，需自行核对参数与结果。</p></aside><p>缓冲、裁剪、重投影、合并、面积计算及 <code>run_algorithm</code> 在创建产物前校验每个输入图层的源 CRS，无效时返回 <code>SourceCrsInvalid</code>。数据检查仍可读取无 CRS 图层；有效的自定义 CRS 不要求必须有 EPSG 编号。任务脚本需自行验证 CRS 与运算结果。</p>

## 示例：创建缓冲区

<p>先将输入文件放在当前项目 workspace 内，检查 CRS。若需要按米计算，应先转换到适合该地区的米制投影坐标系。随后可让 Agent：</p><blockquote>检查 roads.gpkg 的坐标系，在确认距离单位为米后生成 100 米缓冲区，保存为 roads-buffer.gpkg，并报告结果路径。</blockquote><p><code>buffer</code> 的参数示例：</p><pre><code class="language-json">{&quot;input&quot;:&quot;roads.gpkg&quot;,&quot;distance&quot;:100,&quot;output&quot;:&quot;roads-buffer.gpkg&quot;}</code></pre><p>该示例假设输入已经使用适当米制投影。对地理坐标系直接使用 100 不等于 100 米。</p>

## 文件与结果边界

<p>workspace 是会话启动时的 <code>--cwd</code>，服务经 MCP roots 取得。数据检查、固定空间工具与 <code>run_algorithm</code> 的输入必须位于 workspace 内，可检查 GeoJSON、GeoPackage、Shapefile、GeoTIFF；具体算法还要求对应的图层类型。这些受控入口拒绝外部路径、URL、数据库 URI、VRT、SQL、脚本和任意表达式。</p><p>输出支持普通 <code>.geojson</code> / <code>.gpkg</code> 文件名，写入 <code>.tunmo-gis/&lt;executionId&gt;/</code>，不覆盖原始输入。<code>outputs</code> 中每项给出文件名、workspace 相对路径 <code>workspacePath</code>、大小与媒体类型；下一步用 <code>workspacePath</code> 作为输入。每次调用启动一个独立的 QGIS 进程，最长 15 分钟，不保留上一次的内存图层。失败或取消后留下的部分文件不是成功结果。</p>

## 在当前会话执行任务脚本

<p><code>execute_python</code> 接受 workspace 内 UTF-8 <code>.py</code> 的 <code>script</code> 路径和可选 JSON 对象 <code>params</code>。脚本定义 <code>run(context, params)</code>，使用插件 Runtime 中已有的 PyQGIS、GDAL 或 Processing；每次调用读取新的脚本快照，修改后可在当前会话再次执行，无需重装插件或重开会话。</p><p><code>context</code> 提供 workspace、输入路径检查、本次独立的输出目录、Processing feedback、进度与取消；脚本返回 JSON 对象，并在 <code>outputs</code> 中声明本次目录里的 GeoJSON / GeoPackage 产物。脚本上限 256 KiB，参数上限 64 KiB，最长执行 15 分钟。</p><p>普通 Python 以当前用户权限运行；context 的路径校验不构成整个解释器的文件或网络沙箱。仅执行获授权的任务，保持共享 Runtime 只读，不安装 pip 或 Conda 包。插件的 <code>qgis</code> Skill 说明工具选择与脚本契约。</p>

## 内容依据

- `packages/plugins/resources/plugin-indexes.json`
- `apps/agent/src/commands/plugin-cli.ts`
- `packages/plugins/src/plugin-index.ts`
- `packages/plugins/src/plugin-mcp.ts`
- `packages/plugins/src/plugin-names.ts`
- `docs/plugin-index.md`
- `docs/adr/0023-plugin-server-host-conventions.md`
- `docs/adr/0025-v1-gis-modules-migrate-to-plugins.md`
- `docs/plugin-platform-work-changes.md`
