# pc-on

> **In use, outside Flux** — this folder is not listed in `clusters/homelab/` on purpose: the Job runs once and exits, so it is applied on demand instead of reconciled by Flux:
>
> ```bash
> kubectl delete job pc-on -n arduino --ignore-not-found
> kubectl apply -k apps/pc-on/overlays/homelab
> ```

Application for remotely turning on the desktop PC via an Arduino.

## Why

The desktop PC runs Windows 11 with Solidworks and AutoCAD — heavy software that stays off when not in use. This app sends a signal to an Arduino connected to the PC, which triggers the power button remotely. Allows starting the machine from anywhere without physically touching it.

## Layout

- `base/`: generic manifests
- `overlays/homelab/`: homelab-specific patches
