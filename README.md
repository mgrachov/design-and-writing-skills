# Design and writing skills

Two agent skills for deliberate graphic design and clear writing. Use them independently or together to develop a message, write the copy, and compose the artwork.

Maintained by [FunshoCornelius](https://github.com/FunshoCornelius).

## The skills

| Skill | Use it for | What it emphasizes |
| --- | --- | --- |
| [graphic-logo-design](skills/graphic-logo-design/SKILL.md) | Posters, flyers, social graphics, logos, wordmarks and visual identities | Hierarchy, balance, typography, spacing, restrained supporting elements, editable artwork and real vector logos |
| [copywriting-content](skills/copywriting-content/SKILL.md) | Website copy, emails, articles, social posts, brochures and design copy | Audience, message, factual support, voice, logical sequencing and useful editing |

Both interview only when missing information affects the result. They distinguish approved content from editable drafts and preserve decisions across revisions. The design skill includes a compact copywriting reference for artwork; the writing skill handles broader writing assignments.

These are instruction packages, not image generators or design applications. They do not include fonts, stock assets, paid services or MCP servers. The host agent needs suitable tools for the requested output. Image generation, vector editing and visual inspection capabilities vary by environment.

## Install in Claude Code

Give Claude Code this instruction:

```text
Install graphic-logo-design and copywriting-content from
https://github.com/FunshoCornelius/design-and-writing-skills

Read the README and both SKILL.md files. Copy the complete folders
under skills/ into my personal ~/.claude/skills/ directory.
Preserve their supporting references. If either destination already
exists, compare it first and preserve local modifications.
Verify both installations and show how to invoke them.
```

Or run these commands on macOS or Linux from the directory where you want to keep the repository. This first-install example skips an existing destination rather than overwriting it:

```sh
git clone https://github.com/FunshoCornelius/design-and-writing-skills.git
cd design-and-writing-skills
mkdir -p "$HOME/.claude/skills"
for skill in graphic-logo-design copywriting-content; do
  destination="$HOME/.claude/skills/$skill"
  if [ -e "$destination" ] || [ -L "$destination" ]; then
    printf 'Already exists; compare before updating: %s\n' "$destination"
  else
    cp -R "skills/$skill" "$destination"
  fi
done
```

Personal skills belong in `~/.claude/skills/`. For project-only installation, copy them into `.claude/skills/` inside that project. Invoke `/graphic-logo-design` or `/copywriting-content`, followed by the brief. You can also ask Claude to use both by name. See [Claude Code skill documentation](https://code.claude.com/docs/en/skills).

## Install in Codex

Ask Codex:

```text
Use $skill-installer to install both skills from
https://github.com/FunshoCornelius/design-and-writing-skills:
- skills/graphic-logo-design
- skills/copywriting-content

Preserve any existing local modifications and verify installation.
```

For manual installation, copy the complete skill folders into `~/.agents/skills/` for personal use, or `.agents/skills/` for a project. Avoid installing duplicate copies of the same skill in multiple discovery locations. Some existing setups use `~/.codex/skills/`; check existing installations before adding copies. If a new skill does not appear, restart Codex. See [official skill documentation](https://developers.openai.com/codex/skills/).

## Install in Claude web or desktop

Download each skill ZIP separately:

- [Graphic and logo design ZIP](https://github.com/FunshoCornelius/design-and-writing-skills/raw/refs/heads/main/downloads/graphic-logo-design.zip)
- [Copywriting and content ZIP](https://github.com/FunshoCornelius/design-and-writing-skills/raw/refs/heads/main/downloads/copywriting-content.zip)

Enable **Code execution and file creation** in **Settings → Capabilities**. Open **Customize → Skills**, choose **+ → Create skill → Upload a skill**, upload each ZIP and enable both. Organization settings may control availability. Use these individual archives rather than GitHub's whole-repository ZIP. See [Claude's installation instructions](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Usage examples

In Codex:

```text
Use $copywriting-content and $graphic-logo-design to create an
Instagram flyer for my beginner pottery class. Develop the message
and copy first, then design it. Ask only for missing information
that materially affects the result. Do not invent class details.
```

In Claude Code:

```text
/graphic-logo-design Create a logo for my business. Interview me
where necessary, then develop the concept and an editable vector.
```

For writing:

```text
Use the copywriting-content skill to turn these notes into an
article for first-time business owners. Preserve my voice and
introduce unfamiliar ideas before relying on them. Flag unsupported
claims instead of inventing evidence.
```

For combined work in Claude, explicitly request both skill names and describe the deliverable. Include the audience, purpose, format, exact required copy and available assets when known.

## Preferences and customization

The design skill currently defaults to readable sans-serif for digital graphics, reflecting its original user's preference. This is not a ban on serif or a universal design rule. An explicit brief or established brand identity takes precedence. Edit that preference if it does not fit your work.

Keep each `SKILL.md` with its `references/` directory. The `agents/openai.yaml` files provide Codex interface metadata; the reusable workflow lives in Markdown. Supporting references load only when relevant.

## Update an installation

Run `git pull --ff-only` in your repository checkout. Compare installed files with the updated `skills/` folders before replacing them, preserving local edits. Uploaded Claude ZIPs are snapshots; update the uploaded skill when you want a newer version.

If you maintain this repository, regenerate each archive from its corresponding folder under `skills/`, preserving the skill folder as the ZIP's top-level directory. Commit source and matching archives together.

## Basis and limitations

The design workflow records its [research sources](skills/graphic-logo-design/references/sources.md). The writing workflow adapts methods from the author's installed writing-fragments, writing-shape, writing-beats, edit-article, humanizer and unslop skills. These upstream skills are not installation dependencies.

The packages have had metadata, local reference and archive consistency checks. They have not undergone comparative behavior or output-quality benchmarks. They do not guarantee originality, legal clearance, conversion improvements or a particular quality level. Final work still needs review against its brief and production requirements.
