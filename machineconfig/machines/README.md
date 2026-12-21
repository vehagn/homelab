# machines

One `Machine` per file, `<name>.yaml`, named after the machine (its hostname).
Everything about one machine is here, including the Talos documents only it gets:

```yaml
apiVersion: thyroros.dev/v1alpha1
kind: Machine
metadata:
  name: node-1             # any DNS label: lower case, digits and hyphens
spec:
  role: controlplane       # or worker
  uuid: 03000200-0400-0500-0006-000700080009
  serial: ""
  mac: "02:00:00:00:00:01"
  tokenSha256: ""          # sha256 of the token on its boot medium
  address: 192.0.2.11      # where Thyra reaches its Talos API once installed
  patches:                 # optional: Talos documents for this machine alone
    - apiVersion: v1alpha1
      kind: LinkAliasConfig
      name: lan
      selector:
        match: mac(link.permanent_addr) == "02:00:00:00:00:01"
```

`thyra bootstrap` writes a Machine for each machine it enrols; add `patches` by hand.

A machine shows up as pending in Thyra (`thyra machines`) when it boots its boot medium.
Its config is common/, then <role>/, then its `spec.patches`, with the hostname set to
its name (`thyra render <name>` to see it). Nothing here is secret: the token itself
lives only on the boot medium and in your local secrets.
