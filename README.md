# INGEOTEC plugins

The `ingeotec` catalog (marketplace) of the plugins by
[INGEOTEC](https://github.com/INGEOTEC). This repository holds only the
catalog; the code of each plugin lives in its own repository. The catalog is
two files, one for each format:

| File | Read by |
| --- | --- |
| `.claude-plugin/marketplace.json` | Claude Code and GitHub Copilot CLI |
| `.agents/plugins/marketplace.json` | Codex CLI |

Website: <https://ingeotec.github.io/plugins/>.

| Plugin | What it does |
| --- | --- |
| [issue-pilot](https://github.com/INGEOTEC/issue-pilot) | Implements your issues one by one, unattended, on a single branch ready for review. |
| [bib-curator](https://github.com/INGEOTEC/bib-curator) | Curates the bibliography of a LaTeX manuscript: finds, verifies, enriches, and prunes references. |
| [text-judge](https://github.com/INGEOTEC/text-judge) | Classifies text with the small model of your coding agent: several formulations of a rubric, a majority vote, and their agreement as the measure of reliability. *In development.* |

## Install

In Claude Code:

```
/plugin marketplace add INGEOTEC/plugins
/plugin install issue-pilot@ingeotec
/plugin install bib-curator@ingeotec
/plugin install text-judge@ingeotec
```

The part after the `@` is the catalog name, `ingeotec`. The other hosts are
under [Other hosts](#other-hosts).

## Why a repository of its own

A plugin and a catalog are different things. A plugin is described by its
manifest (`.claude-plugin/plugin.json`, and `.codex-plugin/plugin.json` for
Codex CLI), which always lives in the plugin's repository. A catalog only
lists plugins and says where to fetch each one. The catalog of the group
lives here so that it does not depend on any one plugin, and each new plugin
is one more entry.

A user cannot have two catalogs with the same name, so INGEOTEC has one,
named `ingeotec`, for every host that uses one. The install id of a plugin,
such as `issue-pilot@ingeotec`, is therefore the same in all of them.

## Other hosts

- **GitHub Copilot CLI** reads the same `.claude-plugin/marketplace.json`
  as Claude Code:

  ```bash
  copilot plugin marketplace add INGEOTEC/plugins
  copilot plugin install issue-pilot@ingeotec
  ```

- **Codex CLI** reads `.agents/plugins/marketplace.json`:

  ```bash
  codex plugin marketplace add INGEOTEC/plugins
  codex plugin add bib-curator@ingeotec
  codex plugin add issue-pilot@ingeotec
  ```

  The Codex catalog lists bib-curator and issue-pilot. Each plugin needs
  a `.codex-plugin/plugin.json` manifest in its repository.
  To uninstall either plugin, run its removal command.

  ```bash
  codex plugin remove bib-curator@ingeotec
  codex plugin remove issue-pilot@ingeotec
  ```

  Removing the shared marketplace is optional. Keep it if you still use
  other INGEOTEC plugins.

  ```bash
  codex plugin marketplace remove ingeotec
  ```

- **OpenCode** does not use catalogs. Each plugin is installed from its own
  repository: `opencode plugin add git+https://github.com/INGEOTEC/<plugin>`.

## Adding a plugin

**To the catalog of Claude Code and GitHub Copilot CLI.** Add one entry to
the `plugins` array of `.claude-plugin/marketplace.json`, with a `github`
source pointing to the plugin's repository. The entry's `name` must equal
the `name` in the plugin's own `.claude-plugin/plugin.json`. Check the file
with `claude plugin validate .`, and install the plugin from a local clone
before publishing, since a wrong `repo` only shows up at install time.

**To the catalog of Codex CLI.** The plugin needs a Codex manifest,
`.codex-plugin/plugin.json`, at the root of its repository. Add one entry to
the `plugins` array of `.agents/plugins/marketplace.json`, with a `url`
source, the HTTPS Git URL of the plugin's repository:

```json
{
  "name": "issue-pilot",
  "source": {
    "source": "url",
    "url": "https://github.com/INGEOTEC/issue-pilot.git"
  },
  "policy": {
    "installation": "AVAILABLE",
    "authentication": "ON_INSTALL"
  },
  "category": "Developer Tools"
}
```

The entry's `name` must equal the `name` in the plugin's
`.codex-plugin/plugin.json`. `claude plugin validate .` does not read this
file, so check it by hand from a local clone of this repository. A user
cannot have two catalogs named `ingeotec`, so remove the published one
first and put it back afterwards:

```bash
codex plugin marketplace remove ingeotec
codex plugin marketplace add /path/to/this/clone
codex plugin add <plugin>@ingeotec
codex plugin remove <plugin>@ingeotec
codex plugin marketplace remove ingeotec
codex plugin marketplace add INGEOTEC/plugins
```

## License

Apache-2.0.
