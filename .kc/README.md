# Homelab patches

This fork tracks mbillow/localthings and adds local patches on top of each
upstream release. The default branch `kc` only holds these patches and the
sync workflow; `main` stays equal to upstream.

- `full-range-sweep.patch`: when the stored secure port stops answering and
  the normal lookup finds nothing, sweep UDP 1024-65535 with a DTLS
  ClientHello and use the port that answers. Needed for soundbars (HW-Q990B)
  in a different VLAN than Home Assistant: their port is kernel-assigned,
  moves on every power cycle and is never advertised across subnets.
  Upstream issue: https://github.com/mbillow/localthings/issues/977

`.github/workflows/kc-sync.yml` runs daily, builds `<upstream tag>-kc1` from
the latest upstream release with these patches and publishes it with the
`localthings.zip` asset HACS installs from. Remove a patch here once upstream
fixes the issue; when all are gone, switch HACS back to mbillow/localthings.
