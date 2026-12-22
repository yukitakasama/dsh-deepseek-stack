# dsh-deepseek-stack

An open-source DeepSeek Harness plugin that exposes the upstream
[`aicodeking/deepseek-stack`](https://github.com/aicodeking/deepseek-stack)
skills through DSH's official skill registry and model-facing `skill` tool.

## What it does

The plugin mounts the bundled `skills/` directory with
`@deepseek-ai/dsh-skill-filesystem`. DSH discovers each direct
`<name>/SKILL.md` bundle, shows its frontmatter description in the session
skill catalog, and loads the full instructions on demand.

The package includes the standard `dsh.bundle.patch` declaration and a
package-owned `cordis.patch.yml`, so it can be placed directly in a profile's
`dsh.profile.bundles` list.

The upstream skill text is shipped as-is in this public plugin. Personal
policy adaptations belong in a separate downstream pack overlay and are not
part of this repository.

## Install

Install this package as a DSH profile bundle:

```bash
pnpm add dsh-deepseek-stack
```

The host must provide the DSH 0.2.2 skill registry packages declared in
`peerDependencies`.

## Upstream and license

See [UPSTREAM.md](UPSTREAM.md) for the exact source commit, synchronization
notes, and upstream license. The contents under `skills/` are MIT-licensed
third-party content from aicodeking/deepseek-stack; see
[LICENSES/deepseek-stack-MIT.txt](LICENSES/deepseek-stack-MIT.txt).

The adapter code, build scripts, and documentation authored by yukitakasama are
licensed under the [Yukitakasama Public License 1.0 (YKPL-1.0)](https://github.com/yukitakasama/yukitakasama-public-license/blob/main/LICENSE).
The Chinese text controls. Earlier versions of the adapter were MIT-licensed;
see [LICENSE-MIT](LICENSE-MIT). The YKPL does not apply to the upstream `skills/`
content.
