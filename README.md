# cca-lead1-test

Security-test repository for verifying a HackerOne report against
`anthropics/claude-code-action` (untrusted-PR command deny-list bypass).

NOT production code. All content is test-only, marked
`HUNTER-TEST-20261203-LEAD1`.

## What is tested

Whether Claude Code, when run by this action on a pull request from an
author without write access, can run commands the deny-list is supposed
to block (`python3.11`, absolute paths like `/usr/bin/python3`, repo
scripts like `./scripts/test.sh`) while the listed ones (`python3`,
`bash`) stay blocked.
