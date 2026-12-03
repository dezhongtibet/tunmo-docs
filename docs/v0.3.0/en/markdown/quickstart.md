# Installation and quickstart

> Documentation version: v0.3.0

Run the Agent from source and establish a session through standard input and output.

## Set up your environment

<p>Node.js ≥ 24.0.0 and pnpm ≥ 12.0.0 are required. The full offline suite has verified Node 24.0.0, 24.21.0, 25.9.0, and 26.10.0; future untested versions need separate validation. Run the following commands from the root of your local tunmo-agent repository:</p><pre><code class="language-bash">pnpm install --frozen-lockfile
pnpm check:deps</code></pre><p>The repository no longer includes the <code>optional-extensions/</code> submodule, so a source installation does not need read access to the private <code>tunmo-plugins</code> repository. QGIS and GeoPandas are added as plugins from the signed plugin index; see <a href="qgis.md">QGIS</a>.</p><p>For a Windows source installation, also run <code>node scripts/build-windows-helper.mjs</code> to generate the process supervisor. Prebuilt releases should include the supervisor for the corresponding platform. Do not mix Agent Node and runtime resources built for different architectures.</p>

## Start the process

<pre><code class="language-bash">pnpm start -- --session-id docs-demo-001 --cwd /absolute/path/to/project</code></pre><p>Replace the example path with your actual project directory. A session ID may contain only letters, digits, periods, underscores, and hyphens, and must start and end with a letter or digit. Assign a unique ID to each client task.</p><aside class="note"><strong>Usage note</strong><p>This entry point runs an RPC process, not a terminal chat interface. Project directories are untrusted by default, so project settings and extensions are not loaded. After the user trusts the project, add --trusted-project with the same directory as --cwd. Project extensions run with the current user's permissions.</p></aside>

## Wait for readiness and send a message

<p>stdout contains one JSON object per line; diagnostics go to stderr. After receiving an <code>extension_ui_request</code> with <code>method: notify</code> and a message containing <code>tunmo-agent ready</code>, write the following lines to stdin:</p><pre><code class="language-json">{&quot;id&quot;:&quot;state-1&quot;,&quot;type&quot;:&quot;get_state&quot;}
{&quot;id&quot;:&quot;commands-1&quot;,&quot;type&quot;:&quot;get_commands&quot;}
{&quot;id&quot;:&quot;prompt-1&quot;,&quot;type&quot;:&quot;prompt&quot;,&quot;message&quot;:&quot;Introduce the current project and describe the capabilities available to you.&quot;}</code></pre><p>Model requests require valid model and credential configuration. Process readiness means initialization is complete; it does not mean provider credentials are available. The client should process responses and streaming events line by line, rather than treating each received data chunk as a complete JSON object.</p>

## Next steps

<p>Use <code>get_commands</code> to check for <code>/goal</code>, <code>/tunmo-web-tools</code>, and <code>skill:*</code> commands. Read the <a href="browser.md">browser interaction guide</a> for browser tools and CDP attachment, then the <a href="configuration.md">configuration guide</a> to understand data directories, the <a href="rpc.md">RPC guide</a> to handle messages and cancellation, and the <a href="qgis.md">QGIS</a> and <a href="geopandas.md">GeoPandas</a> pages to add the GIS plugins.</p><p>Closing stdin lets Pi exit normally. <code>--offline</code> enables <code>PI_OFFLINE=1</code>, preventing missing npm/git resources from being fetched at startup. Built-in Web Access also rejects network requests. This is not an operating-system network sandbox, and it does not turn a cloud model into a local model. Offline work still requires resources to be installed and a suitable model to be available.</p>

## Sources

- `README.md`
- `package.json`
- `apps/agent/src/launcher.ts`
- `scripts/build-windows-helper.mjs`
- `extensions/web-access/fetcher.ts`
