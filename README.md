# kind-ocp consumption smoke

Test repo for the [stackrox/kind-ocp](https://github.com/stackrox/kind-ocp)
project (moved from guzalv/kind-ocp on 2026-12-17). GitHub does not
redirect Actions `uses:` references across an owner transfer, so this repo
— under a different owner, unrelated to the stackrox org — proves that the
published composite actions
`stackrox/kind-ocp/.github/actions/create` and
`stackrox/kind-ocp/.github/actions/delete` can be consumed end to end from
a clean GitHub-hosted runner after the transfer.

This is a test repo. It holds one manually dispatched workflow
(`consumption-smoke.yaml`) that creates one `api-surface` profile cluster
with the `v0.4.4` release, asserts the OpenShift API surface through the
emitted kubeconfig, and deletes the cluster.
