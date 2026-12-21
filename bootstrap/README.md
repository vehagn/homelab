# bootstrap

What a new cluster needs before anything else runs on it, as plain Kubernetes manifests:
thyra bootstrap applies each file once, in name order, as soon as Kubernetes answers, and
waits for its Jobs to finish. By hand it is the same:

```
for f in bootstrap/*.yaml; do kubectl apply -f "$f"; done
```

Applied files are noted in the ConfigMap kube-system/thyra-bootstrap, so a later
thyra bootstrap (more machines) applies only files that are new. Changing a file here
changes nothing in a running cluster: by then what it installed is Flux's, or yours.

Talos config stays in machineconfig/, and only what a machine needs to boot is there.
