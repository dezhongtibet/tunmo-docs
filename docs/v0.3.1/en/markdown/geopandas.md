# GeoPandas vector analysis

> Documentation version: v0.3.1

The GeoPandas plugin provides vector data inspection, spatial joins, file conversion, controlled scripts, and task Python in the current session, using a runtime separate from QGIS.

## Before you begin

<p>GeoPandas is provided by the MCP plugin <code>cn.tunmo.tools.geopandas</code>. It is independent of the QGIS plugin; adding one does not add the other. Add, enable, disable, and update it as described for <a href="qgis.md">QGIS</a>, using the plugin ID <code>cn.tunmo.tools.geopandas</code>:</p><pre><code class="language-bash">node apps/agent/bin/tunmo-extension.mjs plugin review cn.tunmo.tools.geopandas --from-index --account-key ACCOUNT_KEY
# Present the review result and obtain user confirmation; replace DIGEST with the returned digest.
node apps/agent/bin/tunmo-extension.mjs plugin add cn.tunmo.tools.geopandas --from-index --confirm DIGEST --account-key ACCOUNT_KEY</code></pre><p>After adding it, start the Agent with the same identity option and open a new session. The plugin server prepares the runtime in the same way: when <code>state</code> from <code>runtime_status</code> is <code>missing</code>, call <code>prepare_runtime</code>; nothing is downloaded until the user agrees to the plan. The runtime is installed under <code>~/.tunmo/agent/plugin-shared/cn.tunmo.tools.geopandas/</code> and shared by all identities. The plan gives the actual download size; at the time of writing it is about 0.4–0.7 GB.</p><aside class="note"><strong>Usage note</strong><p>If this machine has the v1 module <code>geopandas</code> installed, use <code>plugin migrate geopandas</code> instead; see <a href="modules.md">v1 modules and migration</a>.</p></aside>

## Ten tools

<p>The <code>geopandas</code> server exposes its tools as <code>direct</code>, with full names of the form <code>mcp__cn_tunmo_tools_geopandas__geopandas__&lt;tool&gt;</code>. The list below uses short names. Compared with v1, the <code>geopandas_</code> prefix is gone and the parameters are the same as in v1.</p><dl><dt>runtime_status</dt><dd>Check whether the runtime is installed. When it is, <code>details</code> reports the versions of CPython, GeoPandas, GDAL, GEOS, PROJ, and other components.</dd><dt>prepare_runtime</dt><dd>Return a download plan, or download and install the runtime with <code>confirm</code>.</dd><dt>inspect_dataset</dt><dd>source and optional layer; inspect vector data, CRS, fields, and bounds.</dd><dt>read_file</dt><dd>source and optional layer / max_rows (0–100); return a bounded preview.</dd><dt>buffer</dt><dd>input and distance, with optional layer / dissolve / output. Requires a projected CRS and rejects distances in longitude/latitude coordinates.</dd><dt>reproject</dt><dd>input and target_crs, with optional layer / output.</dd><dt>spatial_join</dt><dd>input and overlay with matching CRS; how is left/right/inner, with optional op and output.</dd><dt>write_file</dt><dd>input and output, with optional layer; write GeoJSON or GeoPackage.</dd><dt>run_script</dt><dd>code, with optional input / output; combine controlled data operations.</dd><dt>execute_python</dt><dd>script and optional params; run task Python from the current workspace in the plugin's runtime.</dd></dl>

## Controlled scripts

<p>Supported features include assignment, JSON literals, lists and dictionaries, and read, write, summarize, len, buffer, reproject, spatial_join, and head. DataFrames expose only to_crs, head, and copy.</p><pre><code class="language-python">gdf = read(&quot;projected-points.gpkg&quot;)
gdf = buffer(gdf, 100)
write(gdf, &quot;buffer.gpkg&quot;)
result = summarize(gdf)</code></pre><p>The example input must have an appropriate projected CRS. Pass this code as the code parameter of run_script; do not run it in system Python.</p><aside class="note"><strong>Usage note</strong><p>This is an explicitly defined subset of Python syntax, not a complete Python sandbox. It does not support import, loops, arbitrary attributes, network APIs, pip, or general Python functions. The entire AST is validated before interpreted execution; eval/exec are not used.</p></aside>

## Execution and results

<p>GeoPandas uses its own independent runtime. It does not depend on QGIS or install dependencies during tool calls. Each call starts a separate worker process that keeps no variables between calls and runs for at most 15 minutes.</p><p>Inputs to fixed tools and <code>run_script</code> are limited to GeoJSON, GeoPackage, and Shapefile files inside the workspace; URLs, database URIs, VRT, and paths outside the workspace are rejected. Task Python uses context for validated data reads and writes. Results are written to <code>.tunmo-geopandas/&lt;executionId&gt;/</code>. Outputs support only <code>.geojson</code> and <code>.gpkg</code> and do not overwrite existing data. <code>outputs</code> gives the <code>workspacePath</code> to use as the input to the next step. Partial files left after a failure, cancellation, or exceeded output limit are not successful results.</p>

## Run task scripts in the current session

<p>When fixed tools and controlled scripts cannot express your task, create a UTF-8 <code>.py</code> file in the workspace, define <code>run(context, params)</code>, and pass its <code>script</code> path and optional <code>params</code> to <code>execute_python</code>. Use libraries already present in the runtime, such as GeoPandas, Shapely, and pandas, for dissolve, overlay, and field calculations.</p><p><code>context.read</code>, <code>context.write</code>, <code>context.summarize</code>, and <code>context.progress</code> provide input validation, GeoJSON or GeoPackage artifact registration, summaries, and progress reporting. Return a plain JSON object. Each call reads a fresh code snapshot. Scripts are limited to 256 KiB, parameters to 64 KiB, and execution to 15 minutes.</p><p>Ordinary Python runs with the current user's permissions; context validation does not sandbox the entire interpreter. Run only authorized tasks and do not modify the shared runtime. After editing a script, you can call it again in the current session without restarting the session. The <code>run_script</code> allowlist remains unchanged. The plugin's <code>geopandas</code> Skill describes tool selection and the script contract.</p>

## Sources

- `packages/plugins/resources/plugin-indexes.json`
- `apps/agent/src/commands/plugin-cli.ts`
- `packages/plugins/src/plugin-mcp.ts`
- `packages/plugins/src/plugin-names.ts`
- `docs/adr/0023-plugin-server-host-conventions.md`
- `docs/adr/0025-v1-gis-modules-migrate-to-plugins.md`
- `docs/plugin-platform-work-changes.md`
