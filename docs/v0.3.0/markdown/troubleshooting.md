# 故障排查

> 文档版本：v0.3.0

先确认失败发生在哪个入口，再检查配置、资源与会话状态。

## 启动失败或没有就绪通知

<ol><li>确认 Node 和 pnpm 版本，以及 --session-id / --cwd 是否有效。</li><li>读取 stderr；不要将诊断混入 stdout JSONL 解析。</li><li>检查依赖与发行资源；源码 checkout 先执行 pnpm install --frozen-lockfile，再执行 pnpm check:deps。</li><li>若配置被修复，检查 .bak 备份并恢复有效字段。</li></ol><p>内置文件摘要不匹配时恢复相符发行内容。只有正在开发并明确需要重封装内置内容时，才使用项目的 seal-release 流程；不要把重新签认作为跳过校验的通用修复。</p><p>浏览器工具首次使用失败时，查看 <code>extension_ui_request</code> 中的状态和错误通知。离线且缺少 Chrome 时先在联网会话中完成自动安装；Linux ARM64 需安装系统 Chromium。连接已有 CDP 浏览器时检查端点是否可达。</p>

## 进程就绪但模型没有响应

<p>先用 get_state 确认状态，再检查模型、提供商凭据和网络。默认配置不会自动提供模型访问权限。查看原生错误事件，不将 ready 当成认证成功。</p>

## GIS 工具未出现

<ol><li>运行 <code>node apps/agent/bin/tunmo-extension.mjs list --kind plugin --account-key ACCOUNT_KEY</code>，确认当前身份添加并启用了 <code>cn.tunmo.tools.qgis</code> 或 <code>cn.tunmo.tools.geopandas</code>。</li><li>启动 Agent 时带同一个身份参数；不带身份参数时会创建新的游客目录，其中没有插件。添加或启用插件后新开会话。</li><li>通过原生 <code>prompt</code> 发送 <code>/tunmo-extensions</code>，在 <code>plugins</code> 段查看插件与服务是否加载；没有加载的插件在 <code>skipped</code> 中给出原因。</li><li>工具已出现但提示运行环境没有准备好时，按 <a href="qgis.md">QGIS</a> 页调用 <code>runtime_status</code> 与 <code>prepare_runtime</code>。</li></ol><p>装过 v1 模块的机器：第一个身份迁移后，v1 在这台机器上停用，还没迁移的身份没有 GIS 工具。对这些身份运行 <code>plugin migrate</code>，见 <a href="modules.md">v1 模块与迁移</a>。QGIS 与 GeoPandas 是两个插件，分别添加或迁移。</p><p>只能经代理上网时：Agent 不读系统代理设置与 PAC。启动 Agent 时在环境中提供 <code>HTTPS_PROXY</code> 等变量，或写进 Pi 设置的 <code>httpProxy</code>；插件服务继承这些设置后才能取 Catalog 和下载运行环境。</p>

## 平台、计划或内容错误

<dl><dt>RuntimeIncompatible</dt><dd>检查 Agent Node 的实际架构、系统版本和 Catalog 匹配范围。没有兼容的条目就不能使用该插件；迁移时 v1 保持原样。</dd><dt>ConfirmationRequired</dt><dd>先获取计划或审阅结果，再确认其 planId 或 digest；内容在两步之间变了时重新审阅。</dd><dt>InstallationPlanExpired</dt><dd>计划过期或内容变化，重新取计划并确认。</dd><dt>DataTransferDenied</dt><dd><code>--offline</code> 下需要联网的步骤（插件索引、插件归档、Runtime Catalog 或下载）不发请求；联网后重试。</dd><dt>ModuleNotFound</dt><dd><code>tunmo-module</code> 的 plan、update、repair 不再可用，或这台机器没有装过该 v1 模块。GIS 工具改由插件提供。</dd><dt>pending-dependencies</dt><dd>扩展已发现但运行依赖未完整就绪，先补齐已验证制品。</dd><dt>SourceCrsInvalid</dt><dd>先通过数据来源确认并修复源 CRS，再执行 QGIS 空间运算；不要用目标 CRS 猜测输入坐标系。</dd><dt>ExecutorUnavailable</dt><dd>检查当前平台所需监督器与发行资源；Windows 开发构建需要相应 helper。</dd></dl>

## 结果文件或磁盘空间问题

<p>从成功工具结果中的 workspacePath / Artifact 引用定位文件。被取消任务的输出可能不完整。卸载不会删除用户数据或下载缓存，仍被会话引用的环境会保留；先正常结束会话，再通过管理入口回收。</p><p>更新状态未刷新时先 plan；status 本身不联网。资源怀疑损坏时运行 check，不根据历史 health 推断当前所有字节完好。</p>

## 内容依据

- `README.md`
- `apps/agent/src/launcher.ts`
- `packages/extension-host/src/host.ts`
- `docs/optional-module-management.md`
- `docs/plugin-platform-work-changes.md`
- `docs/adr/0024-plugin-servers-inherit-proxy.md`
- `packages/extension-sdk/README.md`
