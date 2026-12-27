# Rules for coding agents

Never put a `Claude-Session:` line, or any other claude.ai session link or ID,
in a commit message, a pull request, an issue, a release note or a comment.

`pdlgen` deletes a `CLAUDE.md` in the root of this repository. It keeps this
folder, because the name starts with a dot.
