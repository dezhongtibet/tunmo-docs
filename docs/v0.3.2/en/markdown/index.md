# Welcome to Tunmo Agent

> Documentation version: v0.3.2

Connect models, tools, and geospatial workflows. Explore what Tunmo Agent can do and start your first session.

## Meet Tunmo Agent

<p>Tunmo Agent is a Node.js / TypeScript Agent process built on Pi. It provides native JSONL RPC, tool extensions, and managed runtimes for clients. The client handles interaction and task scheduling; the Agent handles sessions, tool execution, and resource lifecycles.</p><p>You can ask the Agent to research information, read web pages, and keep working toward a goal. You can also add the QGIS and GeoPandas plugins as needed to process geospatial data in your project.</p>

## Start here

<div class="cards"><a href="quickstart.md"><span>01 / GET STARTED</span><h3>Start your first session ↗</h3><p>Set up your environment, start the process, and send your first message.</p></a><a href="web-access.md"><span>02 / CAPABILITIES</span><h3>Explore built-in capabilities ↗</h3><p>Web search, Goal mode, and reusable Skills.</p></a><a href="qgis.md"><span>03 / GEOSPATIAL</span><h3>Add GIS plugins ↗</h3><p>Add the plugins, prepare their runtimes, and learn about tools and data output.</p></a><a href="rpc.md"><span>04 / DEVELOPERS</span><h3>Connect your client ↗</h3><p>Use native RPC and the separate management interface.</p></a></div>

## Capabilities and availability

<ul><li><strong>Core sessions:</strong> Each task has its own Agent process, using native Pi messages and tool events.</li><li><strong>Browser interaction:</strong> Open pages, inspect snapshots, click, fill forms, and capture screenshots; Chrome can be prepared automatically on first use.</li><li><strong>Built-in capabilities:</strong> Web Search, Web Read, Goal mode, and the tunmo-agent / skill-creator Skills.</li><li><strong>GIS plugins:</strong> QGIS and GeoPandas are provided as MCP plugins, added per identity from the Tunmo signed plugin index. The plugin servers prepare their runtimes; the plan shows which platforms are available.</li><li><strong>Extension development:</strong> Manifest-driven registration, shared runtimes, artifact storage, and execution control.</li></ul><aside class="note"><strong>Usage note</strong><p>QGIS and GeoPandas are not part of the Agent release and are not added by default. Both adding a plugin and downloading its runtime require user confirmation first. For machines with v1 modules installed, see “v1 modules and migration”. Cloud execution currently has only a local simulation backend that must be explicitly enabled.</p></aside><p>The plugin index address and public key ship with the release in <code>packages/plugins/resources/plugin-indexes.json</code>. Downloading plugins does not require read access to the <code>tunmo-plugins</code> repository. See <a href="quickstart.md">Quickstart</a> and <a href="qgis.md">QGIS</a> for setup instructions.</p>

## Choose your reading path

<p><strong>Users:</strong> Start with Quickstart, then learn about the inputs and outputs of web access, Goal mode, and GIS. This documentation describes Agent capabilities; it does not assume that your client already has buttons for them.</p><p><strong>Client developers:</strong> Focus on sessions and RPC, configuration, GIS plugins and v1 migration, and troubleshooting. The client is responsible for confirming plugin additions, migrations, and runtime downloads, and for creating new sessions.</p><p><strong>Extension developers:</strong> Start with extensions and the SDK, then shared runtimes. Use the complete examples in the repository.</p>

## Sources

- `README.md`
- `package.json`
- `packages/plugins/resources/plugin-indexes.json`
- `docs/architecture.md`
