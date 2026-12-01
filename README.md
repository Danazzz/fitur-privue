# Fitur Privue

Fitur Privue packages **`feature-preview`**, an Agent Skill for people who build software with AI and want to understand each change while they can still steer it. After a coding session, invoke the skill on its own to find one change you can try. When you ask it to build a feature, it shows the first working interaction as development proceeds.

## Try the example first

Download [the room occupancy demo](examples/occupancy.html) and open the saved file in your browser. All data is fictional. The demo runs offline as a single HTML file.

| Choose | What you should see |
| --- | --- |
| Garden | 2 occupied, 1 available |
| Hill | 1 occupied, 1 available |
| Empty | A message saying the property has no rooms yet |

Change the selection twice. Each room is marked occupied or vacant, and the page counts both for the selected property. That small interaction illustrates the kind of evidence the skill asks an agent to provide. The sample page is independent of your application.

## Install

From the project where you want to use the skill, run the following command with Node.js and npm available. The installer lets you choose the agent and installation scope.

```sh
npx skills add Danazzz/fitur-privue --skill feature-preview
```

For a manual installation, download or clone this repository and copy the entire [feature-preview folder](skills/feature-preview/) into one of these locations. The final directory should contain `SKILL.md`.

| Client | This project | All your projects |
| --- | --- | --- |
| Claude Code | `.claude/skills/feature-preview/` | `~/.claude/skills/feature-preview/` |
| Codex CLI | `.agents/skills/feature-preview/` | `~/.agents/skills/feature-preview/` |

Open the target project in a fresh session. In Claude Code, type `/feature-preview`. In Codex CLI, type `$feature-preview` and select the skill. If discovery fails, check the final path for a duplicated folder name. For manual installs, refresh the same folder to update it or remove that copy to uninstall. [Skills CLI](https://github.com/vercel-labs/skills) · [Claude Code skills](https://code.claude.com/docs/en/skills) · [Codex skills](https://developers.openai.com/codex/skills)

## See what just changed

In the repository you are working on, enter `/feature-preview` in Claude Code or `$feature-preview` in Codex, with no arguments. It inspects the working tree first, including staged and new files. On a clean branch it identifies a recent user-facing change and names the commit. You get a destination, an action, an expected result, and a brief account of what was actually checked. The default workflow leaves application code and data alone.

To narrow the preview, supply a feature name or commit. For example, `/feature-preview Show the new property page as an owner`. An authentication redirect can confirm that login is required. The signed-in screen still needs its own check.

## Build and preview a new feature

```text
/feature-preview Add a property filter to the occupancy report. Start with
one property I can select. Give me a test case with a known answer and
explain how the number is calculated. Pause after that first preview.
```

For Codex, start the same prompt with `$feature-preview`. The explicit pause is useful when you want to approve the direction. For routine work, the agent can carry on after sharing a usable checkpoint.

A checkpoint for the bundled example could read:

> **Try it.** Open the demo and select Garden. You should see two occupied rooms and one available room.
>
> **How it works.** Picking a property filters the sample rooms before the page counts their availability.
>
> **Checked.** The three sample properties cover a partially occupied property, an even split, and a property with no rooms. Say which checks you actually performed when reporting on your own change.

## What a preview looks like

| Task | Result you can try |
| --- | --- |
| Web or mobile feature | A reachable page or simulator screen, a test role if needed, a short action, and its expected result. |
| API or command-line change | A sample request or command and the exact field or output to inspect. |
| Export or background process | A small input, a known answer, and the file or record to compare. |
| Internal refactor | An existing user journey or fixture that demonstrates preserved behavior. |

The agent uses the project's existing launch process. A local preview requires a running application and any test accounts its flow needs. A cloud agent may have a different localhost from yours, so the skill calls for a private preview URL or local replay steps. If an agent checks the calculation but cannot open the browser, it should tell you exactly that. The repository does not operate a preview hosting service.

## Project information

Read the [skill instructions](skills/feature-preview/SKILL.md), [privacy notice](PRIVACY.md), and [contribution guide](CONTRIBUTING.md). The package follows the [Agent Skills specification](https://agentskills.io/specification).

## License

The skill, documentation, and example are available under the [MIT License](LICENSE).
