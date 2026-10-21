# Marketplace mechanics

Ticket: "Marketplace mechanics". Context: `garesuta/garesuta-skills` becomes a Claude Code plugin marketplace that lists 6 upstream plugins (caveman, pstack via `git-subdir`, impeccable, ponytail, mattpocock-skills, diagram-design) pinned by `ref`/`sha`, plus one local Workflow Plugin.

Sources: official Claude Code docs at code.claude.com, read 2026-10-21. Quotes are verbatim. Anything marked **Inference** is my reading and the docs do not state it.

| Short name | URL |
| :- | :- |
| [MR] Marketplace reference | https://code.claude.com/docs/en/plugins/marketplace-reference |
| [CM] Create a marketplace | https://code.claude.com/docs/en/plugins/create-marketplace |
| [HM] Host and maintain a marketplace | https://code.claude.com/docs/en/plugins/host-marketplace |
| [LR] Plugin loading reference | https://code.claude.com/docs/en/plugins/loading |
| [IN] Install and manage plugins | https://code.claude.com/docs/en/plugins/install |
| [ORG] Manage plugins for your organization | https://code.claude.com/docs/en/plugins/org |
| [SR] Settings reference | https://code.claude.com/docs/en/settings-reference |
| [CLI] Plugin commands reference | https://code.claude.com/docs/en/plugins/cli-reference |
| [MAN] Plugin manifest reference | https://code.claude.com/docs/en/plugins/manifest-reference |
| [TS] Troubleshoot plugins | https://code.claude.com/docs/en/plugins/troubleshooting |
| [PERM] Configure permissions | https://code.claude.com/docs/en/permissions |

---

## 1. Same plugin name from two marketplaces

Example: `mattpocock-skills@claude-plugins-official` and `mattpocock-skills@garesuta-skills`.

**The plugin ids are distinct, so both copies install and both stay enabled.** A plugin id is `<name>@<origin>` [LR, "Find where a plugin came from"], and `enabledPlugins` keys are `"<name>@<marketplace>"`. Marketplace names must be unique per user: "Each user registers one marketplace per `name`, so a user can't have two marketplaces with the same name registered at once" [MR]. Two marketplaces with different names can each list a plugin called `mattpocock-skills`.

**The two copies collide on the manifest name.** A marketplace plugin has two names [LR, "Entry name and manifest name"]:
- "The entry name in `marketplace.json`: the install and enable key."
- "The `name` in the manifest: what the plugin's components are namespaced under, and what name conflicts compare."

**Hooks: only one copy's hooks run.** From [LR, "Hooks when two enabled plugins share a name"]:
> When you install and enable two plugins with the same manifest name from different marketplaces, both appear as enabled in `/plugin`, but the hooks of one of them are left out. One plugin per name registers the hooks in its `hooks/hooks.json`, and one plugin per name loads a hooks module. When your organization's managed settings turn on one of the copies, that copy holds the name. Otherwise the copy Claude Code loads first holds it.

The `/plugin` **Errors** tab shows a note on the copy that lost: "`Its hooks.json hooks do not run`" or "`Its hooks module does not load`". This note needs v2.1.296 or later. The fix: "disable or uninstall the copy that holds the name, then run `/reload-plugins`."

**Precedence across origin types.** [LR, "Name conflicts"] ranks origins: managed `enabledPlugins` > `--plugin-dir`/`--plugin-url` > installed marketplace plugin > skills-directory plugin > synced from claude.ai. Both copies in our case are "installed marketplace plugin", the same tier. So for hooks, only the paragraph above applies.

**Skills and commands: the docs don't say.** Components are namespaced under the manifest name: "an agent `reviewer` in plugin `deploy-tools` appears as `deploy-tools:reviewer`" [MAN, `name`]. **Inference:** both copies would claim the same `/mattpocock-skills:<skill>` names, and the docs don't say which copy wins. Don't depend on either outcome.

**Renaming the entry doesn't help.** Conflicts compare manifest names, not entry names. If `garesuta-skills` lists the plugin under another entry name (for example `mp-skills`), the upstream `plugin.json` still says `mattpocock-skills`, so the collision stays.

**Guidance: keep exactly one copy enabled.** The docs give two levers:
- **Turn off the other copy in a higher scope.** Precedence is local > project > user ("local setting overrides the project setting, and the project setting overrides the user setting" [IN]). The repo's committed `.claude/settings.json` can set `"mattpocock-skills@claude-plugins-official": false`. That overrides a teammate's user-scope `true`.
- **Opt out on one machine.** "set the id to `false` in `.claude/settings.local.json`" [LR, "Disabled in user settings but still loads"].

`claude plugin list` and `/plugin` show which source won, for example "`Disabled in ~/.claude/settings.json but still loads — project settings enable it, which overrides your user setting`" [LR].

**Relevant here:** this machine already has `mattpocock-skills` 1.3.1 cached under `~/.claude/plugins/cache/claude-plugins-official/`. The same collision is possible for any of the six that Anthropic's directory also lists.

---

## 2. Team settings: `extraKnownMarketplaces` + `enabledPlugins`

### Field shapes [SR]

**`enabledPlugins`**
- "Turn individual plugins on or off, keyed by `plugin-name@marketplace-name`."
- "**Scope**: Any file"
- "**Type**: object mapping `plugin-name@marketplace-name` to a Boolean"
- A plugin with no entry falls back to its `defaultEnabled` value.

**`extraKnownMarketplaces`**
- "**Scope**: Any file. Claude Code honors entries in a repository's `.claude/settings.json` or `.claude/settings.local.json` only after you accept the workspace trust dialog for that folder; in a folder you haven't trusted, including a `-p` run there, it ignores them without a message."
- "**Type**: object mapping a marketplace name to an object with a `source` object and an optional `autoUpdate` Boolean"
- The key must be the marketplace's own `name` from `marketplace.json` [ORG].
- Alias: `additionalMarketplaces`, which needs v2.1.232 or later. Keep the canonical name for a mixed fleet [ORG].
- `autoUpdate` defaults to `false` for third-party marketplaces [SR].
- If several files define the same marketplace name, "Claude Code uses the entry from the highest-precedence file whole" [SR].

**Marketplace `source` types** [MR, "Marketplace sources"]:
- `github`: `repo`, `ref`, `path`, `sparsePaths`
- `git`: `url`, `ref`, `path`, `sparsePaths`
- `url`: `url`, `headers`, `headersHelper`
- `file`: `path`
- `directory`: `path`
- `settings`: `name`, `plugins`, `owner`

### Scopes [LR, "Find where a plugin is enabled"]

From lowest precedence to highest:

| Source | File | Reaches |
| :- | :- | :- |
| `--add-dir` | that dir's `.claude/settings*.json` | this session only, `true` only |
| `user` | `~/.claude/settings.json` | you, every project |
| `project` | `.claude/settings.json` (committed) | everyone who clones the repository |
| `local` | `.claude/settings.local.json` | you, this repository only |
| `flag` | `--settings` | this session only |
| `managed` | managed settings | every user the policy covers; no other source overrides it |

"These sources merge key by key."

### What a teammate sees

1. **Workspace trust dialog.** "Claude Code registers the marketplace only after the contributor accepts the workspace trust dialog for that folder" [ORG, "Require plugins per repository"]. The trust gate covers "`enabledPlugins` and `extraKnownMarketplaces` keys" [PERM]. Trusting a parent folder or running with `-p` isn't enough [LR]. Cloud sessions never show the dialog, so they never add repo-declared marketplaces [LR].
2. **Relative-path plugins load automatically** once the marketplace is registered: "A plugin that the marketplace lists by a relative path loads from the marketplace copy once the repository's `extraKnownMarketplaces` entries apply" [ORG]. That covers our local Workflow Plugin.
3. **External-source plugins don't auto-install from project settings.** That covers all six upstream `github`/`git-subdir` entries. "Each contributor sees `Plugin "<name>" is enabled in project settings but isn't installed` until they run `claude plugin install <name>@<marketplace> --scope project`" [ORG]. Also from [LR]: "Claude Code fetches a plugin with an external source only when one of these sources sets it to `true`: Your user settings; A `.claude/settings.local.json` that git doesn't track; The `--settings` flag; Managed settings."
4. **Before install,** `/plugin` shows a trust warning ("A plugin can run hooks and MCP servers, so read the pane before you install" [IN]). Managed `pluginTrustMessage` can add org text to it [ORG].
5. **Project-scope plugins run with restrictions.** Their MCP servers go through per-server approval, `.mcpb` bundles are skipped, and background monitors don't load [LR, "Plugins shared through a repository"].

Shortcut: run `claude plugin marketplace add garesuta/garesuta-skills --scope project` once and commit the `.claude/settings.json` it writes [HM, "Register the marketplace for everyone in a repository"].

### Complete example: a consuming repo's committed `.claude/settings.json`

The plugin keys are the entry `name`s in our `marketplace.json`. `workflow` is a placeholder for the local Workflow Plugin's name. The last line turns off the official-marketplace copy of `mattpocock-skills`, per section 1.

```json
{
  "extraKnownMarketplaces": {
    "garesuta-skills": {
      "source": {
        "source": "github",
        "repo": "garesuta/garesuta-skills"
      },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "caveman@garesuta-skills": true,
    "pstack@garesuta-skills": true,
    "impeccable@garesuta-skills": true,
    "ponytail@garesuta-skills": true,
    "mattpocock-skills@garesuta-skills": true,
    "diagram-design@garesuta-skills": true,
    "workflow@garesuta-skills": true,
    "mattpocock-skills@claude-plugins-official": false
  }
}
```

One-time steps for each teammate, after accepting the trust dialog. The upstream plugins have external sources, so each one needs this:

```bash
claude plugin install caveman@garesuta-skills --scope project
# ...repeat for pstack, impeccable, ponytail, mattpocock-skills, diagram-design
```

To pin the catalog itself to a tag, add `"ref": "<tag>"` to the `github` source [MR]. The per-plugin `ref`/`sha` pins go in `marketplace.json`, not in settings.

---

## 3. `claude plugin validate`

It exists, in the shell and inside a session.

- Shell: `claude plugin validate <path> [options]` [CLI, "plugin validate"].
- Session: "`/plugin validate <path>` — Prints the same report as `claude plugin validate`, inline" [CLI].

**What `<path>` can be:** "The `<path>` is a manifest file or a directory." For a directory, it validates `.claude-plugin/marketplace.json` if present, otherwise `.claude-plugin/plugin.json`, otherwise component files. If both manifests are present, it checks both (v2.1.289 or later) [CLI].

**Flags:**
- `--strict`: "Treat warnings as errors"
- `--json`: one JSON report, v2.1.259 or later

**Exit codes:**
- `0`: `Validation passed` or `Validation passed with warnings`
- `1`: `Validation failed`
- `2`: `Unexpected error during validation: <reason>`

**What it checks** [CM, "Problems that validation reports"]: JSON syntax, missing required fields, name rules, a relative `source` containing `..`, unknown fields (as warnings), and the `plugin.json` of each relative-path plugin.

**What it misses:**
- From a marketplace directory it "doesn't open the skill, agent, command, or hook files of plugins the marketplace lists in other directories... validate each plugin directory" [CLI].
- Fetch errors for remote sources (our `github`/`git-subdir` entries) and reserved official names only show up at add or install time [CM, MR "Failures that validation doesn't catch"].

Usage for this repo:

```bash
claude plugin validate . --strict                     # marketplace.json + its entries
claude plugin validate ./plugins/<workflow-plugin>    # the local plugin's own files
```

---

## 4. Naming rules and required fields

### Marketplace `name` [MR, "Top-level fields"]

"letters, digits, `.`, `_`, and `-`, starting with a letter or digit, and no `..`." Validation errors include "`Marketplace name cannot contain spaces. Use kebab-case`". Claude Desktop also caps names at 128 characters (a warning).

**Reserved names** [MR, "Reserved names"]:
- **Official:** `claude-code-marketplace`, `claude-code-plugins`, `claude-plugins-official`, `anthropic-marketplace`, `anthropic-plugins`, `agent-skills`, `anthropic-agent-skills`, `life-sciences`, `knowledge-work-plugins`, `claude-for-legal`, `claude-for-financial-services`, `financial-services-plugins`, `first-party-plugins`, `claude-tag-plugins`
- **Community:** `claude-community`, `claude-plugins-community`, `healthcare`
- **Plugin directory:** `anthropic-plugin-directory`, `claude-plugin-directory`
- **Impersonation:** names that impersonate an official one (e.g. `official-claude-plugins`, `claude-plugins-v2`), any non-ASCII name, and other spellings of a reserved name (e.g. `claude.code.plugins`)
- **Built-in origins:** `inline`, `builtin`, `skills-dir`, `synced`, `claude-plugin-test`
- **Package tools:** `npm`, `pip`, `uv`, `cargo`, `github`, `gh`, in any casing
- **JS object members:** `constructor`, `toString`, etc.
- **Prefix:** anything starting with `claudeai-`
- **Download folders:** another registered GitHub marketplace's `<owner>-<repo>` download folder name
- **Claude Desktop (warning only):** `org`, `org-provisioned`, `unknown`

`garesuta-skills` breaks none of these. One caveat: since this repo is `garesuta/garesuta-skills`, its download folder is `garesuta-garesuta-skills`, which isn't the marketplace name. **Inference:** this only matters if some other marketplace tries to use the name `garesuta-garesuta-skills`.

### Plugin `name`

**Marketplace entry** [MR, "Plugin entries"]: "letters, digits, `.`, `_`, and `-`, starting with a letter or digit". Two entries with the same name are an error: "`Duplicate plugin name "x" found in marketplace`".

**`plugin.json`** [MAN, `name`]: "It must be non-empty, with no spaces, `@`, `:`, path separators, control characters, or bidirectional-formatting characters; use kebab-case."

**Reserved-looking plugin names:**
- Error: starts with `claude-`, `anthropic-`, `anthropics-`, `cc-plugin-`
- Error: is exactly `claude`, `anthropic`, `anthropics`, `claude-code`, `claude-mods`
- Error: puts `official` beside `claude` or `anthropic`
- Warning: has `claude`, `anthropic` or `anthropics` as a whole word anywhere else

**Keep the entry name equal to the manifest name** [CM, "Keep the entry name and the manifest name the same"]. Otherwise installs by the manifest name fail with "`Plugin "<manifest-name>" not found in marketplace "<marketplace>"`". For the six upstream plugins, the entry `name` must equal each upstream `plugin.json` `name`.

### Required vs optional top-level `marketplace.json` fields [MR]

"`name`, `owner`, and `plugins` are required."

| Field | Status | Notes |
| :- | :- | :- |
| `name` | required | rules above |
| `owner` | required | object; "`name` is required; `email` and `url` are optional" |
| `plugins` | required | array; "Each entry is validated on its own, so one invalid entry doesn't fail the marketplace" |
| `$schema` | optional | ignored at load time |
| `description` | optional | validate **warns** when missing |
| `version` | optional | marketplace manifest version |
| `metadata.description`, `metadata.version` | optional | alternate location for the two above |
| `metadata.pluginRoot` | optional | base dir for bare plugin source names (v2.1.239+) |
| `forceRemoveDeletedPlugins` | optional | uninstall removed plugins on users' machines |
| `allowCrossMarketplaceDependenciesOn` | optional | array of marketplace names |
| `renames` | optional | old plugin name → new name or `null` |

Unknown keys are ignored at load and produce validate warnings [MR].

**Per entry:** `name` and `source` are required. A relative `source` must start with `./` and resolve from the marketplace root (the directory that holds `.claude-plugin/`) [MR].

**Pinning upstreams:** `github`, `url` and `git-subdir` all take `ref` and `sha`. `sha` is "a full 40-character lowercase commit SHA. When you set both `ref` and `sha`, Claude Code checks out `sha`" [MR].

`git-subdir` example shape (for pstack):

```json
{ "name": "pstack", "source": { "source": "git-subdir", "url": "owner/repo", "path": "plugins/pstack", "ref": "v1.0.0", "sha": "<40-hex>" } }
```

**Versioning:** "Don't set `version` in both `plugin.json` and the marketplace entry" [HM]. With no `version`, a `git-subdir` version is the 12-char commit SHA plus a hash of the path [LR].
