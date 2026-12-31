# Host glibc pin

The image pins and holds the host's glibc (`libc6`, `libc-bin`) at `glibc_version` in
`plugins/playbooks/os_setup/versions.yml`, through the `glibc_pin` role. This page says why, and
how to move it.

## Why

The SDRplay service, `sdrplay_apiService`, runs on the host. Its clients run in containers:
blah2 (the radar) and retina-spectrum (the setup wizard's RF scan). The client library hands
samples across through process-shared condition variables in `/dev/shm`, so the host's glibc
and the container's glibc both operate on the same condition variable objects.

Debian's glibc `2.36-9+deb12u15` (December 2026) changed how condition variables work
internally: it is the fix for upstream glibc bug 25847, "lost wakeups". When the two sides run
different glibc builds, the service's `pthread_cond_signal` never wakes the client. The client
then only collects samples when its timed wait expires:

- blah2 processes about 0.195 CPIs a second instead of 2.0;
- retina-spectrum's sweep passes take about 28 s instead of about 2 s;
- the host journal fills with `libusbDriverCallback: Error: USB buffer overflow`.

**Matched glibc is fine either way.** Measured on owl-ded9, 2026-12-30/31, service glibc
against client glibc: deb12u14 with deb12u14 2.000 CPIs/s; deb12u15 with deb12u15 2.000;
mismatched in either direction 0.195. blah2-arm's `docs/runtime-base-image.md` has the
evidence for the image side.

## What the pin does

- `/etc/apt/preferences.d/glibc-pin` gives `glibc_version` priority 1001 for the glibc
  packages, so neither Debian's security archive nor the Raspberry Pi archive can move them.
  Both already publish deb12u15 builds: Debian's `2.36-9+deb12u15`, and the Raspberry Pi
  archive's `2.36-9+rpt2+deb12u15`, which apt would otherwise prefer.
- The role then installs `glibc_version` explicitly, downgrading if the image already holds a
  newer build, and puts `libc6` and `libc-bin` on hold, so an `apt upgrade` on a running node
  cannot move them.

`2.36-9+deb12u14` is Debian bookworm main's build: the same glibc as the blah2 and
retina-spectrum runtime images (`debian:bookworm-20261123-slim`). Nodes built before this pin
run the Raspberry Pi archive's `2.36-9+rpt2+deb12u14`, which is the same glibc release plus
Widevine patches and works with those images.

## Moving it

Move it only in a release that moves the images' glibc too:

1. blah2-arm: the runtime `FROM` line and the glibc check in `Dockerfile`
   (`docs/runtime-base-image.md`).
2. retina-spectrum: the runtime `FROM` line and the glibc check in `Dockerfile` (README,
   "Runtime base image").
3. Here: `glibc_version` in `versions.yml`.

Then check a node before releasing: blah2's `/api/timing` must show `nCpi` rising at 2 a second
(at `cpi: 0.5`), and retina-spectrum's sweep passes must take about 2 s.

Check a host's glibc: `dpkg-query -W libc6`. Check an image's:

```bash
docker run --rm --entrypoint sh <image> -c '/lib/$(uname -m)-linux-gnu/libc.so.6 | head -1'
```

Running the SDRplay service in a container built from the same base as its clients would remove
this coupling altogether. That is a planned project; until it lands, this pin is what keeps
hosts and images matched.
