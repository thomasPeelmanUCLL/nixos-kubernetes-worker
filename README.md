# NixOS Kubernetes worker

Machine-specific configuration for k8s-worker-1 in the verified CloudStack dual-stack lab. For a different machine, replace the hardware configuration, SSH authorized key, node addresses, interface, and peer addresses before deployment.

## Status

The repository uses **Calico VXLAN** (IPv4 pod pool 10.244.0.0/16, natOutgoing true, vxlanMode Always, ipipMode Never, UDP 4789, MTU 1450). IPv6 pod networking is not configured or validated under Calico.

**Calico re-verified 2026-12-02** at worker revision `59fa1d00fd879ed0798d0a867dba1e5ad14f4d4c`:

- Fresh pods scheduled on k8s-worker-1 use eth0 as the default interface (default via 169.254.1.1 dev eth0) and reach the API server (10.1.1.237:6443) and the service IP (10.96.0.1:443). 5 of 5 pods passed after `nixos-rebuild switch`, and 1 of 1 after a reboot.
- `/etc/cni/net.d/` contained `10-calico.conflist` and `calico-kubeconfig` after `nixos-rebuild switch`, after a containerd and kubelet restart, and after a reboot of the worker and control node.
- calico-node was Running on both nodes after the reboot.

Known gaps: the `ipset` binary is missing on the worker, so Calico ipsets are unverified. A Flannel `FLANNEL-FWD` firewall rule remains on the worker.

The Flannel results below were made on 2026-11-13 at worker revision `778e14bbe478d5cb6862d69c316621362a100b5f` and are historical.

## Verified 2026-11-13 (Flannel)

- Kubernetes 1.36.3; worker Ready at private IPv4 10.1.1.71.
- Ordinary scheduler-selected workload ran on the worker.
- IPv4/IPv6 pod traffic passed between control and worker in both directions.
- HTTP passed through both IP families of a Service and its DNS name.
- Worker DNS resolved kubernetes.default.svc.cluster.local.
- Running system and persistent system profile matched; kubelet had no initial unschedulable registration taint.

Configuration revision tested: `778e14bbe478d5cb6862d69c316621362a100b5f`.

See [deployment runbook](docs/deployment.md). The matching control repository is `thomasPeelmanUCLL/nixos-kubernetes-control`; cluster-wide CoreDNS manifests live there.

## Short local workflow

Run inside the intended checkout on the worker, after installing enrollment secrets:

```sh
nix build --no-update-lock-file --out-link ./result .#nixosConfigurations.k8s-worker-1.config.system.build.toplevel
sudo ./result/bin/switch-to-configuration dry-activate
# Review the preview; use test activation and rollback protection for risky changes.
sudo nixos-rebuild switch --flake .#k8s-worker-1
```

The flake imports configuration.nix, the machine's hardware configuration, modules/worker.nix, modules/calico.nix, and modules/control-firewall.nix. Do not rebuild from the unrelated minimal /etc/nixos configuration. Secrets are not stored in Git. Lab configuration; Calico CNI reboot recovery was checked on 2026-12-02, but production hardening was not validated.
