# @paperclipai/adapter-utils

Shared utilities for Paperclip adapters: process spawning, environment
injection, sandbox/SSH transport, workspace sync, and the round-trip helpers
that move code between the local execution-workspace cwd and wherever the
agent actually runs.

For the adapter-author guide see
[`docs/adapters/creating-an-adapter.md`](../../docs/adapters/creating-an-adapter.md)
and the in-repo notes at [`packages/adapters/AUTHORING.md`](../adapters/AUTHORING.md).

## Local sandbox network denials

When a local-process sandbox uses `networkScope: "allowlist"`, the Paperclip
proxy returns HTTP `403 Forbidden` when policy blocks a target. Treat the 403
status as the stable signal that the sandbox policy denied the request.

For plain HTTP proxy requests, the response body contains a structured error
with code `network_target_denied`. For HTTP CONNECT requests, do not depend on
the response body for diagnostics. CONNECT clients commonly expose the 403
status but discard a non-2xx CONNECT response body. This distinction matters
when an adapter reports whether a request was blocked by policy or failed for
a different network reason.

The proxy must continue to deny targets that are outside the configured
allowlist. Diagnostic handling must not retry a denied target by bypassing the
sandbox or broadening the allowlist.

See [#12328](https://github.com/paperclipai/paperclip/issues/12328) for the
proposal to make the structured CONNECT denial reason available through a
response header as well.

## No-remote-git contract

The local execution-workspace cwd is the only persistence boundary across
runs. No adapter may depend on a git remote for cross-run state.

Adapters that run the agent on a different host should use the SSH round-trip
helpers in [`src/ssh.ts`](./src/ssh.ts):

- `prepareWorkspaceForSshExecution({ spec, localDir, remoteDir })` — bundles
  the local cwd (tracked files, dirty edits, untracked additions, and the git
  history needed to reconstruct it) to `remoteDir` before the run starts. Runs
  with no `git remote` configured.
- `restoreWorkspaceFromSshExecution({ spec, localDir, remoteDir, ... })` —
  syncs the remote cwd back into `localDir` after the run, including any new
  commits the agent created. Also runs with no `git remote` configured.

`prepareRemoteManagedRuntime` in
[`src/remote-managed-runtime.ts`](./src/remote-managed-runtime.ts) wraps both
calls for adapters that want a per-run remote workspace and an automatic
`restoreWorkspace()` finally hook.

The invariant is pinned by the `no-remote-git contract` case in
[`src/ssh-fixture.test.ts`](./src/ssh-fixture.test.ts), which asserts that a
remote-only commit propagates to the local worktree through the
prepare → restore round-trip with no git remote configured at any point. Do
not regress that test.
