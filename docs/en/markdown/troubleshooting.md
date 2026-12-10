# Troubleshooting

Identify where the failure occurs, then check configuration, resources, and session state.

## Startup fails or no ready notification arrives

<ol><li>Check the Node.js and pnpm versions and verify that --session-id / --cwd are valid.</li><li>Read stderr. Keep diagnostics separate from stdout JSONL parsing.</li><li>Check dependencies and release resources. In a source checkout, run pnpm install --frozen-lockfile and then pnpm check:deps.</li><li>If configuration was repaired, inspect the .bak backup and restore valid fields.</li></ol><p>If a browser tool fails on first use, inspect the status and error notices in <code>extension_ui_request</code>. If Chrome is missing in an offline session, allow a connected session to install it automatically first. Linux ARM64 requires system Chromium. For an existing CDP browser, verify that the endpoint is reachable.</p><p>If a built-in file's digest does not match, restore the matching release content. Use the project's seal-release workflow only when actively developing and intentionally resealing built-in content. Do not treat resealing as a general fix that bypasses verification.</p>

## The process is ready but the model does not respond

<p>Use get_state to confirm the current state, then check the model, provider credentials, and network. The default configuration does not automatically grant access to a model. Inspect native error events; ready does not indicate successful authentication.</p>

## GIS tools are missing

<ol><li>Run <code>node apps/agent/bin/tunmo-extension.mjs list --kind plugin --account-key ACCOUNT_KEY</code> and confirm that the current identity has added and enabled <code>cn.tunmo.tools.qgis</code> or <code>cn.tunmo.tools.geopandas</code>.</li><li>Start the Agent with the same identity option. Without an identity option, the Agent creates a new guest directory that has no plugins. After adding or enabling a plugin, start a new session.</li><li>Send <code>/tunmo-extensions</code> through native <code>prompt</code> and check the <code>plugins</code> section to see whether the plugin and its server loaded. Plugins that did not load are listed in <code>skipped</code> with a reason.</li><li>If the tools appear but report that the runtime is not ready, call <code>runtime_status</code> and <code>prepare_runtime</code> as described on the <a href="qgis.md">QGIS</a> page.</li></ol><p>On a machine with v1 modules installed: after the first identity migrates, v1 is disabled on this machine, and identities that have not migrated yet have no GIS tools. Run <code>plugin migrate</code> for those identities; see <a href="modules.md">v1 modules and migration</a>. QGIS and GeoPandas are separate plugins and are added or migrated separately.</p><p>If the network is reachable only through a proxy: the Agent does not read system proxy settings or PAC files. Provide <code>HTTPS_PROXY</code> and related variables in the Agent's environment, or set <code>httpProxy</code> in the Pi settings. Plugin servers inherit these settings, which they need to fetch the Catalog and download the runtime.</p>

## Platform, plan, or content errors

<dl><dt>RuntimeIncompatible</dt><dd>Check the actual architecture and OS version of the Agent's Node.js runtime, along with the Catalog's compatibility range. Without a compatible entry, the plugin cannot be used; during migration, v1 is left unchanged.</dd><dt>ConfirmationRequired</dt><dd>Obtain a plan or review result first, then confirm its planId or digest. If the content changed between the two steps, review it again.</dd><dt>InstallationPlanExpired</dt><dd>The plan has expired or its content has changed. Fetch a new plan and confirm it.</dd><dt>DataTransferDenied</dt><dd>With <code>--offline</code>, steps that need the network (plugin index, plugin archive, runtime Catalog, or download) send no requests. Retry when online.</dd><dt>ModuleNotFound</dt><dd><code>tunmo-module</code> plan, update, and repair are no longer available, or this machine never installed that v1 module. GIS tools are now provided by plugins.</dd><dt>pending-dependencies</dt><dd>The extension has been discovered, but its runtime dependencies are not fully ready. Add the missing verified artifacts first.</dd><dt>SourceCrsInvalid</dt><dd>Confirm and repair the source CRS using the data's provenance before running QGIS spatial operations. Do not guess the input coordinate system from the target CRS.</dd><dt>ExecutorUnavailable</dt><dd>Check the executors the tool declares and the release resources for the current platform. On Windows a missing supervisor no longer produces this error; the Agent runs in degraded mode instead.</dd></dl>

## Result files or disk space issues

<p>Locate files using workspacePath / Artifact references in successful tool results. Output from cancelled tasks may be incomplete. Uninstalling does not delete user data or the download cache, and environments still referenced by sessions are retained. End sessions normally before reclaiming resources through the management entry point.</p><p>If update status has not refreshed, run plan first; status itself does not access the network. Run check if you suspect damaged resources. Historical health values do not establish that all bytes are currently intact.</p>

## Sources

- `README.md`
- `apps/agent/src/launcher.ts`
- `packages/extension-host/src/host.ts`
- `docs/optional-module-management.md`
- `docs/plugin-platform-work-changes.md`
- `docs/adr/0024-plugin-servers-inherit-proxy.md`
- `packages/extension-sdk/README.md`
