# Incident: docker-host saturated by an in-place container build (2026-08-02)

## Summary

An unconstrained `docker build` of the Gridfinity Layout Tool was started on
docker-host (VM 103) to update the stack from `v4.342.0` to `v4.351.0`. The VM
had 2 vCPU and was running 35 containers. The build saturated both cores for
roughly 75 minutes. SSH, all HTTP services, and the Proxmox recovery paths
became unreachable. The VM was recovered by a `qm shutdown` / `qm start` cycle
from the Proxmox node shell.

No data was lost. No configuration was left half-applied.

## Timeline

| Time (approx) | Event |
|---|---|
| 20:20 | `docker build --build-arg GRIDFINITY_VERSION=...v4.351.0` started via `nohup` on docker-host |
| 20:25 | SSH stops completing its banner exchange; build log unreachable |
| 20:30 | HTTP services return `000`; VM answers ICMP only |
| 20:30–21:50 | No remote lever available: no SSH, no qemu-guest-agent, no Proxmox SSH key |
| 21:52 | `qm shutdown 103` then `qm start 103` from the Proxmox node shell |
| 21:54 | All 35 containers back, response times back to single-digit ms |
| 23:05 | `qm set 103 --cores 4 --memory 8192`, VM stop/start |
| 23:08 | Verified 4 vCPU / 7.7 GB visible, swap active, 35 containers healthy |

## Root cause

CPU exhaustion, not memory.

- docker-host had **2 vCPU**. `pnpm install` plus `tsgo` plus a Vite production
  build is a multi-core workload and consumed both cores completely.
- Everything else on the VM was starved of scheduler time. `sshd` could not
  complete a TCP banner exchange, which is why the host looked dead while still
  answering ICMP (kernel-level, no userspace scheduling required).
- `journalctl -b -1 -k` shows **no OOM kills**. The journal is persistent
  (`/var/log/journal` exists), so this is real evidence rather than a missing
  log. Memory was never the failure mode.
- The VM had **zero swap**, so there was no graceful-degradation buffer, though
  in this incident memory pressure never became the binding constraint.

The `Dockerfile`'s `NODE_OPTIONS=--max-old-space-size=1536` caps a single Node
process's old-space heap. It does not limit process count, Vite's worker
parallelism, or CPU use, so it provided no protection here.

## Contributing factors

- The build was run directly on a shared host carrying AdGuard, Immich,
  Vaultwarden, Bambuddy, and 31 other containers, with no `--cpus` or `--memory`
  limit and no check of available capacity first.
- **qemu-guest-agent is not running** on docker-host, despite
  `main/docs/install/phases/05-docker-host.md` installing and enabling it and
  `main/docs/reference/current-live-state.md` recording a 2026-07-05 guest-agent
  check. This removed `qm guest exec` as a recovery path and forced a full VM
  restart where a targeted `pkill` would have sufficed. See Follow-ups.
- No Proxmox SSH key exists on the operator workstation, so hypervisor-level
  recovery required the web UI.

## Diagnostic dead end worth recording

During the incident, DNS queries to `192.168.20.102:53` from the operator
workstation timed out and were reported as a LAN DNS outage. That conclusion was
wrong. `DOCKER-USER` only permits `192.168.20.1` (router) and `192.168.60.10`
(monitoring) to reach port 53:

```
-A DOCKER-USER -s 192.168.20.1/32  -p udp ... --ctorigdstport 53 -j RETURN
-A DOCKER-USER -s 192.168.60.10/32 -p udp ... --ctorigdstport 53 -j RETURN
```

Those timeouts are the firewall working as designed and would occur against a
perfectly healthy host. There was no baseline measurement to compare against.
AdGuard was certainly starved along with everything else, but no evidence exists
that resolution actually failed for the router.

**Lesson:** on this network, port 53 is not a valid health probe from anywhere
except the router or the monitoring VM. Use the AdGuard UI on 8080 instead.

## Remediation applied

| Change | Detail |
|---|---|
| vCPU | 2 → 4 (`qm set 103 --cores 4`) |
| RAM | 6 GB → 8 GB (`qm set 103 --memory 8192`) |
| Swap | 2 GB `/swapfile` added where there was none; `vm.swappiness=10` |
| nginx | `location /assets/ { try_files $uri =404; }` on the Gridfinity stack |

Rebuildable artifacts:

- `main/configs/docker-host/system/docker-host-swap.conf`
- `main/configs/docker-host/stacks/gridfinity-layout-tool/`

## Follow-ups

- [ ] Restore `qemu-guest-agent` on docker-host and correct the live-state
      record. Without it there is no in-guest recovery lever short of a restart.
- [ ] Add a Proxmox SSH key for the operator workstation so hypervisor recovery
      does not depend on the web UI.
- [ ] Decide where container image builds should run. The `incoming/` directory
      and the `gridfinity-layout-tool-autodeploy` key suggest an off-host build
      was the original design; it should be documented or removed.
- [ ] Consider an Uptime Kuma check that would have caught this — current checks
      did not surface the outage.

## Rule going forward

Do not run source builds on docker-host. If unavoidable, constrain them:

```sh
docker build --cpus 1 --memory 3g -t <tag> .
```

Prefer building elsewhere and delivering a dist tarball to
`/opt/stacks/<service>/incoming/`.
