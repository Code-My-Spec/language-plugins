# CodeMySpec language plugins

These teach [CodeMySpec](https://codemyspec.com)'s agents how to build in your language and framework: where code goes, how to test it, and what has to pass before a change lands.

| You build with | Plugins | Support |
|---|---|---|
| Phoenix | `elixir`, `phoenix-web`, `phoenix-contexts` | Full |
| Ash | `elixir`, `phoenix-web`, `ash` | Limited |
| Dioxus | `rust`, `dioxus` | Limited |

**Don't see yours? [Add it](CONTRIBUTING.md).** A language plugin is mostly Markdown, with a few short scripts.

## What's inside one

The [`rust`](rust) plugin is a good one to read first, because it's small.

| Path | What it does |
|---|---|
| `.claude-plugin/plugin.json` | Name, description and version |
| `skills/architect` | How to plan the structure of an app |
| `skills/coder` | How to write the code |
| `skills/qa` | How to test it |
| `skills/design` | How to design a page, for plugins that draw one |
| `checks/` | Scripts that fail a piece of work. One per kind of work. |
| `guards` | Files that keep the tests honest. A reviewer sees every change to them. |
| `tests` | The folders tests live in |
| `ci/` | The image the project's CI runs in |

Plugins stack. A language plugin covers the language, and a framework plugin adds what's special about the framework, so `dioxus` builds on `rust`.

## Good to know

The plugins run inside CodeMySpec's loop, along with a shared `core` plugin it installs for you. They aren't standalone Claude Code plugins, though the skills are worth reading on their own.

For now CodeMySpec ships its own copy of these files, and we carry merged changes across by hand.

[Apache-2.0](LICENSE). The Dioxus starter app includes [Tailwind CSS](https://tailwindcss.com) and [daisyUI](https://daisyui.com), both MIT.
