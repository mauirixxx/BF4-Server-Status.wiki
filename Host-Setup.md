# BF4 Server Watcher --- Host Setup

> **Status:** Preliminary / living infrastructure document\
> **Purpose:** Baseline instructions and sizing guidance for BF4 Server
> Watcher v3 distributed hosts.

This file should be updated as the v3 architecture, deployment process,
DNS conventions, PostgreSQL design, and production telemetry mature.

## 1. Scope

BF4 Server Watcher v3 is planned as a distributed service using multiple
Ubuntu hosts connected across the existing private/VPN networks. A
single Docker image is intended to support multiple runtime roles, with
worker identity and role assignment coordinated through PostgreSQL.

This document covers host preparation and current infrastructure
guidance. It does **not** yet constitute the final v3 production
deployment procedure.

## 2. Known Sites and Networks

  Network              Site name
  -------------------- -----------
  `192.168.200.0/24`   rental
  `192.168.10.0/24`    makawao
  `192.168.5.0/24`     honolulu
  `192.168.21.0/24`    kahului

All four networks are continuously interconnected and are candidates for
distributed worker placement.

The project owns `bf4statusbot.com`. It is intended to become the
internal DNS namespace for the multi-host deployment. Exact host/FQDN
conventions are still to be finalized. Hostnames should remain stable
and should not encode temporary worker roles that may later move between
nodes.

## 3. Supported Host Operating Systems

Current supported Ubuntu Server LTS targets:

-   Ubuntu 24.04 LTS
-   Ubuntu 26.04 LTS

The bootstrap script should reject unsupported Ubuntu releases rather
than silently continuing with an untested configuration.

## 4. Current VM Sizing Guidance

Sizing is deliberately conservative and should be revised from
production telemetry rather than speculation.

### Standard v3 worker

-   **CPU:** 2 vCPU
-   **RAM:** 2 GB
-   **Storage:** 32 GB

### Multi-role / likely Discord-leader candidate

-   **CPU:** 2--4 vCPU
-   **RAM:** 4 GB
-   **Storage:** 32 GB

Discord leadership by itself is not expected to require additional disk
capacity.

### Why 32 GB storage?

A tested Ubuntu/Docker host provisioned with a 160 GB virtual disk
reported approximately:

-   12 GB total root-filesystem usage
-   3.1 GB under `/usr`
-   4.5 GB under `/var`
-   2.57 GB of Docker images
-   1.62 GB of Docker build cache
-   about 952 MB of build cache reclaimable

The 160 GB virtual disk is therefore substantially larger than an
ordinary v3 worker currently requires. A 32 GB worker disk leaves useful
headroom above the observed installation footprint for Docker images,
package upgrades, logs, temporary data, and application growth.

The existing 8 vCPU / 8 GB RAM / 160 GB worker configuration should be
treated as oversized for ordinary workers unless later telemetry
demonstrates a need for those resources.

### Primary resource constraint

Expected v3 worker constraints are primarily external request pacing,
network/Internet egress behavior, upstream Keeper/Battlelog behavior,
workload coordination/leasing, and HA/failover behavior.

The workload has not shown evidence that ordinary workers are CPU- or
RAM-bound. Resources can be increased later if measured production
telemetry justifies it.

## 5. PostgreSQL Host Sizing

**Do not apply the ordinary 32 GB worker-disk recommendation to the
future dedicated PostgreSQL host.**

Size the database host separately based on:

-   database and player-history growth
-   PostgreSQL WAL requirements
-   replication requirements
-   backup retention
-   restore/cutover workspace
-   logs and storage I/O
-   future HA requirements

A dedicated PostgreSQL host is not a hard prerequisite for v3.0.0. The
existing PostgreSQL deployment may remain in place while worker
distribution is introduced and validated. The dedicated database split
is planned for v3.1.0.

## 6. Bootstrap Script

Current bootstrap script:

``` bash
setup-bf4-node.sh
```

Supported roles:

``` text
worker
database
combined
```

Examples:

``` bash
sudo ./setup-bf4-node.sh worker
sudo ./setup-bf4-node.sh database
sudo ./setup-bf4-node.sh combined
```

Permanent hostname changes are optional while the final internal naming
convention is being designed.

## 7. Upload and Execute the Bootstrap Script

After uploading (or downloading via "curl -O https://bf4statusbot.com/setup-bf4-node.sh") `setup-bf4-node.sh`, **make it executable before running
it**:

``` bash
chmod +x setup-bf4-node.sh
```

Then, for a worker:

``` bash
sudo ./setup-bf4-node.sh worker
```

The `chmod +x` step is part of the normal setup procedure and should not
be omitted from future host-build instructions.

## 8. Worker Bootstrap Responsibilities

Worker-mode bootstrap prepares the minimum host dependencies needed for
a containerized worker, including Docker Engine, the Docker Compose
plugin, PostgreSQL client tools, application-directory preparation, and
service verification.

Expected completion resembles:

``` text
[BF4] Verification
active
Docker version ...
Docker Compose version ...
active

BF4 bootstrap complete
Role:      worker
Hostname:  <hostname>
App dir:   /opt/bf4-serverwatcher
```

A successful bootstrap does **not** mean BF4 Server Watcher itself has
been deployed.

## 9. Items Intentionally Not Configured by Bootstrap

The current bootstrap does not configure:

-   BF4 Server Watcher deployment
-   `DATABASE_URL` or application secrets
-   remote PostgreSQL access
-   firewall policy
-   internal `bf4statusbot.com` DNS
-   v3 `WORKER_ID`
-   database-backed worker-role registration
-   final worker leases/leadership configuration

These belong to later deployment stages and should not be silently
guessed by the bootstrap script.

## 10. Planned v3 Worker Identity

Each v3 worker should eventually have a stable `WORKER_ID`. Temporary
runtime responsibilities should not be encoded permanently into
hostnames.

Planned concepts include stable worker identity, a PostgreSQL-backed
worker registry, heartbeats, leases, draining state, dynamically
assigned work roles, movable Discord leadership, and graceful failover.

The `.env` file should eventually contain primarily bootstrap/static
values such as `DATABASE_URL`, `WORKER_ID`, and required secrets.
Runtime polling policy should move to PostgreSQL.

## 11. Distributed Polling Principles

Adding workers or public egress IPs must **not** automatically multiply
total upstream request volume.

The distributed architecture exists to improve resilience, failure
isolation, workload distribution, per-egress pressure, maintenance
flexibility, and failover behavior.

External work should remain globally coordinated and deduplicated. A
physical BF4 server GUID should not be polled redundantly merely because
multiple Discord guilds or workers reference it.

## 12. Discord Leadership

Exactly one eligible worker should own the active Discord connection at
a time. Leadership should be movable through database-backed
coordination rather than permanently tied to a hostname.

A node expected to carry several roles or frequently hold Discord
leadership may use **2--4 vCPU / 4 GB RAM**, but Discord leadership
alone is not currently considered a high-resource workload.

## 13. Host Verification Commands

Useful commands after provisioning or when evaluating sizing:

``` bash
df -h /
lsblk
docker system df
sudo du -xhd1 / 2>/dev/null | sort -h
htop
```

Prefer measured utilization over increasing VM resources preemptively.

## 14. Storage and Docker Maintenance

Monitor Docker storage periodically:

``` bash
docker system df
```

Do not automatically delete Docker data merely because it is
reclaimable. Confirm cleanup is appropriate before using prune
operations.

If disk use grows unexpectedly:

``` bash
sudo du -xhd1 / 2>/dev/null | sort -h
```

Then inspect the largest directory, for example:

``` bash
sudo du -xhd1 /var 2>/dev/null | sort -h
```

## 15. PostgreSQL Connectivity --- Future Work

The final worker-to-database procedure still needs to document
PostgreSQL listening configuration, `pg_hba.conf`, firewall rules,
database/user creation, credential handling, TLS decisions, a stable
database endpoint, connection verification, backup/restore, cutover, and
rollback.

Do not expose PostgreSQL broadly to the public Internet.

## 16. Internal DNS --- Future Work

`bf4statusbot.com` is reserved for the project's multi-host internal
naming.

Still to define:

-   worker hostname convention
-   PostgreSQL primary/replica names
-   stable database endpoint
-   HA/proxy endpoint naming
-   DNS update/failover behavior
-   internal-only versus split-horizon resolution

Until finalized, existing hostnames may remain unchanged.

## 17. Deployment --- Future Work

The bootstrap script prepares a host; it does not deploy BF4 Server
Watcher.

The final v3 procedure still needs to define application installation,
`.env`, `DATABASE_URL`, `WORKER_ID`, worker registration, Docker Compose
configuration, migrations/startup, health checks, role verification,
Discord-leadership verification, draining/rolling upgrades, and
rollback.

Git and Docker deployment remain operator-controlled. Server Watcher
itself should not remotely orchestrate Docker hosts.

## 18. Preliminary New-Host Checklist

For a new worker VM:

-   Provision a supported Ubuntu Server LTS release.
-   Start with **2 vCPU / 2 GB RAM / 32 GB disk** for a normal worker.
-   Use **2--4 vCPU / 4 GB RAM / 32 GB disk** if the node is expected to
    carry multiple roles.
-   Confirm private/VPN connectivity.
-   Upload `setup-bf4-node.sh`.
-   Run `chmod +x setup-bf4-node.sh`.
-   Run `sudo ./setup-bf4-node.sh worker`.
-   Confirm Docker and Docker Compose are active.
-   Confirm PostgreSQL client tools are installed.
-   Record `df -h /`, `lsblk`, Docker storage, and resource telemetry.
-   Do not invent final `WORKER_ID`, DNS, database credentials, or
    runtime roles before the v3 procedure defines them.

## 19. Living-Document Rule

`HOST_SETUP.md` should remain the source of truth for BF4 Server Watcher
host provisioning.

When infrastructure decisions are validated through testing, update this
document rather than relying on chat history. Keep supported Ubuntu
versions, VM sizing, storage, bootstrap behavior, dependencies,
site/network names, internal DNS, database connectivity,
firewall/security requirements, worker registration, deployment,
verification, and HA/failover procedures current.

------------------------------------------------------------------------

**Current status:** Preliminary host-preparation baseline. Worker
bootstrap has been exercised on fresh hosts; final v3 deployment, worker
registration, internal DNS, PostgreSQL networking, and HA procedures
remain under development.
