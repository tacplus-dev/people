# people

The people service: the identity graph, in the `people` tenant, on that tenant's Stratum.

It owns XIDs (a human is `spiffe://<td>/users/<xid>`), the `(idp_id, provider_subject)` links that resolve
to them, and each person's tenant memberships: the first-login create, a membership the first time an org
routes a person, Link (merge), Unlink, delete account and sign out everywhere, and the two reads every
token mint makes. Kernel keeps what is stateless (the session credential, its proofs, the per-tenant
exchange) and calls this service. The contract is kernel's `IdentityGraph`
(github.com/tacplus-dev/kernel, `server/.../cluster/IdentityGraph.java`), implemented there on kernel
state until this service replaces it.

Decision records: `identity-session-credential-2026-10-25` and `stratum-per-tenant-2026-10-25`
(schematic roadmap). Work arrives as issues; see github.com/tacplus-dev/looper.

The build is pinned: `build.lock` names the build image by digest, in which the gates (`just gates`) run as build
jobs, without Docker. Moving it to a new digest is a change like any other, landed on the full gates.

## Releases

Until tacplus-dev's first external release, this repository follows main (tacplus-dev/roadmap
`decisions/release-cycle-2026-12-01.md`, rule 5): no `vX.Y.Z` tag, no per-service release to cut. The build
project releases `main-green` (the last commit of main the rolling check found green) by branch, nightly or
at once with the build-now trigger, `{"ref": "main", "inputs": {"repo": "people", "release": "main"}}`
(tacplus-dev/looper README, *Release builds by branch*). With no `Dockerfile` here yet, that release publishes
no image: its gates and security checks are the release, and its record (`release-people`, version `main`)
says `no image (no Dockerfile)`. Once this repository has a service and a `Dockerfile`, its release is
`us-central1-docker.pkg.dev/tacplus-ci/releases/people:main-<commit>` by digest; tagged releases begin with
the first external release (tacplus-dev/tacplus docs/VERSIONING.md).
