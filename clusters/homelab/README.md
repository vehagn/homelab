# clusters/homelab

What Flux applies to the cluster homelab: Kustomizations, HelmReleases, plain
manifests. `flux-system/flux-instance.yaml` is Flux itself: the FluxInstance syncs this
folder from https://github.com/vehagn/homelab.git (feature/new-homelab), itself included, so a change to it is a
commit like any other. `bootstrap/20-flux.yaml` only started it.

Thyra does not read this folder, and Flux does not read `machineconfig/`: the machine
config stays Thyra's, the cluster's workloads Flux's.
