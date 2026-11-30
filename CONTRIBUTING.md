# Contributing to Fitur Privue

Open an issue to describe a repeatable situation where the skill gave unhelpful guidance, or submit a focused pull request. A small reproducible example is particularly valuable for an instruction-only skill.

## Reproduce the behavior

Include the client, relevant version, prompt, available tools, expected outcome, and what you observed. Use synthetic inputs. For a preview issue, include the environment that hosted the app, where you tried to open it, and the exact action that failed. Distinguish a live interaction from a screenshot, unit test, or proposed check.

## Make a change

1. Edit [SKILL.md](skills/feature-preview/SKILL.md) for changes to agent behavior. Keep host-specific detail in the README when users only need it for setup. Preserve the skill name so existing invocations continue to work.
2. Try the [README example](README.md) from a clean copy. Try all three sample properties. For workflow changes, also try a task without a browser and verify the agent provides replay steps and labels what remains unverified.
3. In the pull request, describe the user-visible difference and include a short before-and-after example. State which checks ran and which environments you could not test.

Keep sample projects, screenshots, and logs free of secrets and real customer data. The [privacy notice](PRIVACY.md) explains the relevant data boundaries.
