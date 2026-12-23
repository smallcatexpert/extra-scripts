# Working on extra-scripts

## Repository checks and documentation

Match each backup script to its actual options and config loader. Treat sourced .conf files as executable shell. Document flags, prerequisites, supported versions, installation, configuration, scheduling and updated examples, including idarr.py and requirements.txt.

Explain Unraid deployment, exclusions, retention, backup verification, restore limitations and which containers stop or restart. Keep any managed service inventory current for additions, removals, replacements, images, ports, volumes, dependencies, networks and environment changes.

Run `bash -n` separately on each backup script and sample config, then `python3 -m py_compile idarr.py`. Check documented filenames against the loaders. Use disposable fixtures for cleanup and renaming tests. Never run retention against real backups or interrupt live services.

## Every pull request

For every pull request, review README.md and all affected documentation against the proposed source and configuration. Update them in the same PR whenever functionality, configuration, dependencies, architecture or usage changes. Never change working settings just to match prose.

Remove obsolete claims and distinguish plans from implemented behavior. Keep the README concise and organized. Use inventory tables where useful and link longer guides separately. Never expose credentials, tokens, passwords, API keys or other secrets in examples, diffs, logs or PRs.

Before completion, verify paths, links and examples, run the relevant checks above and review the staged diff for secrets. Run `git diff --cached --check`. In the PR description summarize documentation updates or briefly explain why none were needed. Report checks and any validation gaps.
