## Level 1 — Nudge
Check `man podman-kube-generate` (`-s` / `--service` and `-f` output file) and `man podman-kube-play`.

## Level 2 — Approach
1. Run `podman kube generate -s -f ~/workspace/04-11/exported-stack.yaml export-source-pod`.
2. Add `hostPort: 8411` under `containerPort: 8080` in the `Pod` spec (`podman kube generate -s` omits `hostPort` in Podman 5/6, and `podman kube play` ignores `kind: Service`).
3. Run `podman pod rm -f export-source-pod`, then `podman kube play ~/workspace/04-11/exported-stack.yaml`.

## Level 3 — Key Commands
```bash
podman kube generate -s -f ~/workspace/04-11/exported-stack.yaml export-source-pod
sed -i '/containerPort: 8080/a\      hostPort: 8411' ~/workspace/04-11/exported-stack.yaml
podman pod rm -f export-source-pod
podman kube play ~/workspace/04-11/exported-stack.yaml
```
