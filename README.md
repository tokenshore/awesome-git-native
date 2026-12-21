# Awesome Git-Native

A curated list of open source tools that keep issues, reviews, agent memory, notes and data inside a Git repository instead of on a separate server.

Most project state lives outside the code: issues in a hosted tracker, code review in a web app, design notes in a wiki, and, more recently, the memory and task lists of AI coding agents in a vendor's cloud. Git-native tools store that state in the repository itself, as files, commits, notes or custom refs. It then travels with the code: it works offline, it branches and merges with the code, it is synced with `git push` and `git fetch`, and its full history is kept by Git. This matters for coding agents in particular, because an agent can read and update its task list or memory with the same tools it already uses for code, and several agents can share that state without extra services or credentials. This list collects issue trackers, review systems, agent memory and session tools, wikis, data tools and libraries that work this way.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are projects by the maintainers of this list; see [Disclosure](#disclosure).

## Contents

- [Issue and task trackers](#issue-and-task-trackers)
- [Code review and collaboration](#code-review-and-collaboration)
- [Agent memory, sessions and provenance](#agent-memory-sessions-and-provenance)
- [Notes, wikis and content](#notes-wikis-and-content)
- [Data, large files and secrets](#data-large-files-and-secrets)
- [Libraries for building git-native tools](#libraries-for-building-git-native-tools)
- [Reference](#reference)
- [Related lists](#related-lists)

## Issue and task trackers

- [Beads](https://github.com/gastownhall/beads) - Graph issue tracker for coding agents, built on the Dolt database, that can sync its data through a ref on the project's Git remote and tracks dependencies between tasks.
- [git-bug](https://github.com/git-bug/git-bug) - Distributed, offline-first bug tracker that stores issues as Git objects, with command-line, terminal and web interfaces and bridges to GitHub and GitLab.
- [git-dit](https://github.com/git-dit/git-dit) - Decentralised issue tracker that stores issues and their discussion as Git commits.
- [git-issue](https://github.com/dspinellis/git-issue) - Git-based decentralised issue management in a shell script, with import and export for GitHub and GitLab.
- [git-native-issue](https://github.com/remenoscodes/git-native-issue) - Distributed issue tracking embedded in Git that works locally and syncs through any Git remote, with no server required.
- [Grite](https://github.com/tokenshore/grite) - Repo-local issue tracker that keeps issues as an append-only event log in Git refs, with CRDT merging and locks so several agents can share one task list (maintained by the list authors).

## Code review and collaboration

- [Gerrit NoteDb](https://gerrit-review.googlesource.com/Documentation/note-db.html) - Gerrit Code Review's storage format, which keeps review metadata such as votes and comments in Git refs alongside the code.
- [git-appraise](https://github.com/google/git-appraise) - Distributed code review system that stores review requests and comments in Git notes (archived; listed for its historical importance).
- [Radicle Heartwood](https://github.com/radicle-dev/heartwood) - Peer-to-peer code collaboration stack in which issues and patches are stored as Git objects and replicated between peers.

## Agent memory, sessions and provenance

- [Entire CLI](https://github.com/entireio/cli) - Hooks into the Git workflow to capture AI agent sessions as you work and index them alongside the commits they produced.
- [Git AI](https://github.com/git-ai-project/git-ai) - Git extension that records in Git notes which lines were written by AI agents, and keeps that attribution through rebases, squashes and merges.
- [OKF Agent Memory](https://github.com/okf-memory/okf-agent-memory) - Git-native persistent memory for AI coding agents, with local search over memories stored in the repository.
- [ownmem](https://github.com/grpcer/ownmem) - Git-native memory for AI coding agents that gives deterministic local recall to Claude Code, Codex, Cursor and others.
- [Perenna](https://github.com/scarletkc/Perenna) - Lightweight, Git-backed permanent memory for AI agents.
- [Vouch](https://github.com/vouchdev/vouch) - Git-native, review-gated knowledge base for AI agents in which agents propose writes and a human approves them.

## Notes, wikis and content

- [Decap CMS](https://github.com/decaporg/decap-cms) - Git-based content management system for static site generators that commits edits to the repository (formerly Netlify CMS).
- [Foam](https://github.com/foambubble/foam) - Personal knowledge management system for VS Code that keeps linked Markdown notes in a Git repository.
- [Gitit](https://github.com/jgm/gitit) - Wiki that stores its pages in a Git or Darcs repository and renders them with Pandoc.
- [Gollum](https://github.com/gollum/gollum) - Git-powered wiki with a local web interface and support for many markup formats.
- [Obsidian Git](https://github.com/Vinzent03/obsidian-git) - Obsidian plugin that versions a vault with Git, with automatic commit and sync.
- [TinaCMS](https://github.com/tinacms/tinacms) - Headless content management system with visual editing that stores Markdown and JSON content in Git.
- [xlog](https://github.com/emad-elsaid/xlog) - Git-native framework and static site generator for knowledge bases and digital gardens.

## Data, large files and secrets

- [DVC](https://github.com/treeverse/dvc) - Data and machine learning experiment versioning that keeps small metadata files in Git and the data itself in remote storage.
- [Git LFS](https://github.com/git-lfs/git-lfs) - Git extension that replaces large files with pointers in the repository and stores their contents separately.
- [git-crypt](https://github.com/AGWA/git-crypt) - Transparent encryption of selected files in a Git repository.
- [git-secret](https://github.com/sobolevn/git-secret) - Shell tool that stores private data inside a Git repository encrypted with GPG keys.
- [Irmin](https://github.com/mirage/irmin) - Distributed database in OCaml that follows Git's design and can use Git repositories as its storage format.
- [Kart](https://github.com/koordinates/kart) - Distributed version control for geospatial and tabular data, built on Git.

## Libraries for building git-native tools

- [Dulwich](https://github.com/jelmer/dulwich) - Pure Python implementation of Git, usable as a library.
- [gitoxide](https://github.com/GitoxideLabs/gitoxide) - Pure Rust implementation of Git, usable as a library for reading and writing objects and refs.
- [go-git](https://github.com/go-git/go-git) - Extensible Git implementation in pure Go.
- [isomorphic-git](https://github.com/isomorphic-git/isomorphic-git) - Pure JavaScript implementation of Git for Node.js and browsers.
- [libgit2](https://github.com/libgit2/libgit2) - Portable C library implementation of Git with bindings for many languages.

## Reference

- [Git Internals: Git References](https://git-scm.com/book/en/v2/Git-Internals-Git-References) - Chapter of the Pro Git book explaining refs, the mechanism many git-native tools use to store their own data.
- [git-notes](https://git-scm.com/docs/git-notes) - Git documentation for notes, which attach extra information to commits without changing them.

## Related lists

- [awesome-git](https://github.com/dictcp/awesome-git) - Git tools, extensions and resources.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by tokenshore, which also maintains this list. They are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
