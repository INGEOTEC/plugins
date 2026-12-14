# INGEOTEC plugins

The `ingeotec` catalog (marketplace) of Claude Code plugins by
[INGEOTEC](https://github.com/INGEOTEC). This repository holds only the
catalog, `.claude-plugin/marketplace.json`; the code of each plugin lives in
its own repository.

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

## Adding a plugin

Add one entry to the `plugins` array of `.claude-plugin/marketplace.json`,
with a `github` source pointing to the plugin's repository. The entry's
`name` must equal the `name` in the plugin's own `.claude-plugin/plugin.json`.
Check the file with `claude plugin validate .`, and install the plugin from a
local clone before publishing, since a wrong `repo` only shows up at install
time.

## License

Apache-2.0.
