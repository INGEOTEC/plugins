# INGEOTEC plugins

The `ingeotec` catalog (marketplace) of Claude Code plugins by
[INGEOTEC](https://github.com/INGEOTEC). This repository holds only the
catalog, `.claude-plugin/marketplace.json`; the code of each plugin lives in
its own repository.

Website: <https://ingeotec.github.io/plugins/>.

| Plugin | What it does |
| --- | --- |
| [issue-pilot](https://github.com/INGEOTEC/issue-pilot) | Implements your issues one by one, unattended, on a single branch ready for review. |
| [bib-curator](https://github.com/INGEOTEC/bib-curator) | Curates the bibliography of a LaTeX manuscript: finds, verifies, enriches, and prunes references. *In development.* |

## Install

```
/plugin marketplace add INGEOTEC/plugins
/plugin install issue-pilot@ingeotec
/plugin install bib-curator@ingeotec
```

The part after the `@` is the catalog name, `ingeotec`. A user cannot have
two catalogs with the same name: if you added issue-pilot's own repository
as a marketplace (`/plugin marketplace add INGEOTEC/issue-pilot`), remove it
first with `/plugin marketplace remove ingeotec`, then add this one and
install the plugins again.

## Why a repository of its own

A plugin and a catalog are different things. A plugin is described by its
`.claude-plugin/plugin.json`, which always lives in the plugin's repository.
A catalog, `.claude-plugin/marketplace.json`, only lists plugins and says
where to fetch each one. Until now the `ingeotec` catalog lived inside
issue-pilot, with `"source": "./"`. With a second plugin, the catalog of the
group moves here, so that it does not depend on any one plugin and each new
plugin is one more entry.

The catalog keeps the name `ingeotec`. Install ids such as
`issue-pilot@ingeotec` stay the same, so the `enabledPlugins` settings of
existing users remain valid.

## Moving from the catalog inside issue-pilot

Users who added `INGEOTEC/issue-pilot` as a marketplace switch with:

```
/plugin marketplace remove ingeotec
/plugin marketplace add INGEOTEC/plugins
/plugin install issue-pilot@ingeotec
```

Removing a catalog uninstalls its plugins, hence the last line.

On the issue-pilot side, still to do:

- point its install instructions to `INGEOTEC/plugins` (`README.md`, and
  `quarto/index.qmd` and `quarto/pages/install.qmd` of its website), for
  Claude Code and for GitHub Copilot CLI;
- decide when to remove its own `.claude-plugin/marketplace.json`: either
  keep it for a transition period and remove it in a later release, with a
  note in its `CHANGELOG.md`, or remove it now with a migration note.

## Other hosts

- **OpenCode** does not use catalogs. Each plugin is installed from its own
  repository: `opencode plugin add git+https://github.com/INGEOTEC/<plugin>`.
- **GitHub Copilot CLI** reads the same `marketplace.json`
  (`copilot plugin marketplace add INGEOTEC/plugins`). Installing a plugin
  with a `github` source from it has not been tested yet.

## Adding a plugin

Add one entry to the `plugins` array of `.claude-plugin/marketplace.json`,
with a `github` source pointing to the plugin's repository. The entry's
`name` must equal the `name` in the plugin's own `.claude-plugin/plugin.json`.
Check the file with `claude plugin validate .`, and install the plugin from a
local clone before publishing, since a wrong `repo` only shows up at install
time.

## License

Apache-2.0.
