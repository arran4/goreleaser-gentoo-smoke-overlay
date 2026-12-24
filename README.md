# GoReleaser Gentoo smoke overlay

Output overlay for [goreleaser-gentoo-smoke](https://github.com/arran4/goreleaser-gentoo-smoke).
The release workflow generates `app-misc/goreleaser-gentoo-smoke-bin`;
do not hand-edit the generated ebuilds.

Each release PR verifies the exact package, retention, archive records and
cache, then installs it in two isolated Gentoo stage3 containers to check
the binary, documentation, config, symlink, service and init script.
See the [source application's smoke procedure](https://github.com/arran4/goreleaser-gentoo-smoke)
to produce a new candidate.
