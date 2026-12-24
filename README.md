# GoReleaser Gentoo smoke overlay

The `publisher-v005-smoke` branch is a disposable target for
[GoReleaser PR #197](https://github.com/arran4/goreleaser/pull/197). The old
package and its history are kept unchanged. The new test package is
`app-misc/goreleaser-gentoo-smoke-publisher-bin`.

Follow the
[source application's smoke procedure](https://github.com/arran4/goreleaser-gentoo-smoke/tree/publisher-v005-smoke).
Each generated PR targets this branch, not main.

The overlay workflow verifies the exact generated version, the retained ebuild
set and both architecture source records, then installs with systemd enabled
and disabled in separate stage3 containers. It checks the executable, symlink,
renamed configuration, documentation, manpage and init files. It does not
start a service or modify the host.

After reviewing successful PRs for three increasing fresh release tags, only
the most recent two versions of the new package should remain. Never delete or
move existing release tags to rerun this smoke test.
