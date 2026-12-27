# anti-slop

[Español](README.es.md) · [MIT License](LICENSE)

anti-slop is a Codex CLI skill package for creating and reviewing images, checking factual answers, and building or reviewing interfaces. It helps agents notice when a familiar solution is doing the work that the brief or evidence should do. Generation is a creative medium, and intentional choices in the brief take precedence.

| Entry point | Use it for |
| --- | --- |
| `$anti-slop-images` | Create, edit, regenerate, or review images. Load and combine `2d-art`, `animals`, `anthropomorphism`, `realism`, and `sketch` as needed. 2D art is the focus of v1. |
| `$anti-slop-answers` | Verify claims, correct an answer, or review whether its conclusions and citations are supported. Use `research` to find sources, reconcile discrepancies and synthesize evidence. |
| `$anti-slop-ui` | Build, review or revise interfaces. Combine visual direction, responsive layout, flows, accessibility, design systems, copy and motion. |

## Install in a project

Use your existing checkout, or run `git clone <repository-url> anti-slop` with the Git URL for this repository. From the **target project root**, copy all three skill directories into `.agents/skills`. The examples also copy the license and stop if one of the package paths already exists.

PowerShell

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $source = 'C:\anti-slop' # Path to your checkout
    $destination = '.agents/skills'
    $entries = 'anti-slop-images', 'anti-slop-answers', 'anti-slop-ui', 'anti-slop.LICENSE'
    foreach ($entry in $entries) {
        if (Test-Path -LiteralPath (Join-Path $destination $entry)) {
            throw "Already installed at $destination/$entry"
        }
    }
    New-Item -ItemType Directory -Path $destination -Force | Out-Null
    Copy-Item -LiteralPath "$source/skills/anti-slop-images", "$source/skills/anti-slop-answers", "$source/skills/anti-slop-ui" -Destination $destination -Recurse
    Copy-Item -LiteralPath "$source/LICENSE" -Destination "$destination/anti-slop.LICENSE"
}
```

Bash

```bash
(
    set -e
    source_dir="/path/to/anti-slop" # Path to your checkout
    destination=".agents/skills"
    for entry in anti-slop-images anti-slop-answers anti-slop-ui anti-slop.LICENSE; do
        if [ -e "$destination/$entry" ] || [ -L "$destination/$entry" ]; then
            printf 'Already installed at %s\n' "$destination/$entry" >&2
            exit 1
        fi
    done
    mkdir -p "$destination"
    cp -R "$source_dir/skills/anti-slop-images" "$source_dir/skills/anti-slop-answers" "$source_dir/skills/anti-slop-ui" "$destination/"
    cp "$source_dir/LICENSE" "$destination/anti-slop.LICENSE"
)
```

For a **user-wide installation**, use `Join-Path $HOME '.agents/skills'` as the PowerShell destination or `"$HOME/.agents/skills"` in Bash. Choose one scope for a given working project to avoid duplicate entries. Project installations can be checked into the target repository for teammates. Codex scans the working directory and its ancestors up to the repository root for `.agents/skills`. [Official Codex skill guide](https://learn.chatgpt.com/docs/build-skills)

## Use and modify

Start `codex` in the target project and enter `/skills` to check that all three entries appear. Restart Codex if a new entry is missing. Reference a skill explicitly when you want to make sure it is loaded. Codex can also select a skill by context. CLI versions from 0.176.0 omit descriptions from the initial model-visible skill list by default, so contextual selection can vary. [Official Codex skill guide](https://learn.chatgpt.com/docs/build-skills)

```text
$anti-slop-images Review this fox sketch for weight and gesture. Tell me where the pose reads clearly and where it breaks.
$anti-slop-answers Check whether the sources support the conclusion in this draft.
$anti-slop-ui Review the inventory form and fix the retry flow so it keeps the entered quantity.
```

Edit the English instructions under `skills/`. Keep each entry's folder name and `name` in `SKILL.md` in sync, and keep the branch files with their entry point. To try changes, sync all three directories from the checkout to your chosen install scope after reviewing any local edits. Keep the license with redistributed copies. [Agent Skills Specification](https://agentskills.io/specification)

[Evaluation guide](evaluation/README.md) · [Repeatable cases](evaluation/cases.md) · [Research and visual references](docs/references.md)

## Roadmap

See the pilot branches for `images` and `answers`, the `ui` pilot, and the sources and pilot cases for future categories. [Skill roadmap](docs/roadmap.md)
