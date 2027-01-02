sa-rsyslog-server
=================

[![Build Status](https://github.com/softasap/sa-rsyslog-server/workflows/CI/badge.svg?event=push)](https://github.com/softasap/sa-rsyslog-server/actions?query=workflow%3ACI)

Installs [RSysLog](https://www.rsyslog.com/) — the rocket-fast system for log
processing — and configures it as a **remote log collection server**: the
role enables the `imudp` and `imtcp` modules listening on `514/udp` and
`514/tcp`, keeps the `/etc/rsyslog.d/*.conf` include active, and validates
the resulting configuration with `rsyslogd -N1` before every restart (a
broken config would take down the system's logging).

Supported platforms: Ubuntu (jammy, noble), Debian (bookworm, trixie),
Rocky Linux 9 (rsyslog from AppStream), Alpine 3.19+ (community repo,
openrc).

Simple:

```YAML

  roles:
    - {
        role: "sa-rsyslog-server"
      }

```

Advanced (your own rsyslog.conf patches and config parts):

```YAML

  roles:
    - {
        role: "sa-rsyslog-server",
        rsyslog_conf_props:
          - {regexp: '^module\(load="imtcp"\)', line: 'module(load="imtcp" MaxSessions="500")'},
        rsyslog_confd_parts:
          - {src: templates/my-remote-rules.j2, dest: remote-rules}
      }

```

Role variables (defaults, see `defaults/main.yml`):

| Variable | Default | Purpose |
|----------|---------|---------|
| `rsyslog_conf_required_props` | imudp + imtcp listeners on 514, `$IncludeConfig /etc/rsyslog.d/*.conf` | applied by default (the legacy role defined these but never referenced them — the remote listeners were dead as shipped) |
| `rsyslog_conf_props` | `[]` | your additional lineinfile patches for `/etc/rsyslog.conf`, same format |
| `rsyslog_confd_parts` | `[]` | your config parts, each templated into `/etc/rsyslog.d/<dest>.conf` (`{src, dest}` items) |

Quick smoke test from the box:

```sh
logger 'hello-from-the-box'                       # local flow → /var/log/syslog or /var/log/messages
logger -n 127.0.0.1 -P 514 -T 'remote-tcp-probe'  # remote flow over TCP
grep remote-tcp-probe /var/log/syslog             # (or /var/log/messages on EL)
```


Molecule testing
----------------

Default scenario (libvirt/KVM, local): `make molecule-libvirt`
(= `MOLECULE_TEST_ROLE=sa-rsyslog-server poetry run molecule test -s default`)
across ubuntu2404, debian13, rocky9 and alpine319. Acceptance proves the
pipeline actually collects: config valid (`rsyslogd -N1`), 514/tcp + 514/udp
listeners bound, and GOLD log-flow round-trips — a local `logger` marker and
remote `logger -n` (TCP and UDP) markers landing in the family log file
(`/var/log/syslog` on Debian/Ubuntu, `/var/log/messages` on EL/Alpine).
Docker scenario (CI): `make molecule-docker` — geerlingguy
ubuntu2404/ubuntu2604 containers with the safe cgroup-v2 recipe; rsyslog
runs pure userspace, so the same gold acceptance executes in-container.


Copyright and license
---------------------

Code is dual licensed under the [BSD 3 clause] (https://opensource.org/licenses/BSD-3-Clause) and the [MIT License] (http://opensource.org/licenses/MIT). Choose the one that suits you best.

Reach us:

Subscribe for roles updates at [FB] (https://www.facebook.com/SoftAsap/)

Join gitter discussion channel at [Gitter](https://gitter.im/softasap)

Discover other roles at  http://www.softasap.com/roles/registry_generated.html

visit our blog at http://www.softasap.com/blog/archive.html
