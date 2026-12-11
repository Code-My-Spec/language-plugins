# Add a language or framework

Pick something you've shipped real software with. What we need most is what you know that a model gets wrong.

1. **Open an issue** saying what you want to add, so two people don't build the same one.
2. **Copy the closest plugin.** Use `rust` for a new language, or `ash` for a framework on a language we already have.
3. **Write the coder skill first.** Say where code goes, the mistakes to avoid, and one small example from start to finish.
4. **Write the QA skill.** Say how to test a whole feature the way a user would, beyond single functions.
5. **Add the checks.** Each is a script that exits 0 when the work is good. When it fails, it should print what to fix.
6. **Try it on your own project.** Name your plugins in `~/.workflow/config.json` ([how](https://codemyspec.com/documentation/plugins)).
7. **Open a pull request.** Tell us about the app you tried it on.

We test it on a real build, then offer it to everyone in CodeMySpec. That last step is ours, because the list of supported stacks is in the app.

## What makes a good skill

- **Short.** An agent reads all of it on every task. Put the details in separate files and say when to open each one.
- **Specific.** "Never write a migration by hand. Run `mix ash.codegen`" beats "follow best practices".
- **True for the current version.** Models remember old releases. Name the version, and say where to look things up.
- **Yours.** Don't paste in documentation. Link to it.

Fixes to the existing plugins are welcome too. If an agent did something wrong in your project, a line that would have stopped it makes a great pull request.

By contributing, you agree that your work is licensed under [Apache-2.0](LICENSE).
