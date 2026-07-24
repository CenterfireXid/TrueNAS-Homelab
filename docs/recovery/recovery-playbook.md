# Recovery Playbook

Recovering TrueNAS SCALE Applications After Network Changes or Extended Downtime

## Purpose

Restore Docker and TrueNAS SCALE applications that fail to start after network configuration changes or an extended server shutdown.

## Symptoms

One or more of the following may be observed:

- Applications fail to start.
- Applications remain in the "Stopped" state.
- Applications immediately fail after attempting to start.
- All this while:
  - TrueNAS web interface is accessible.
  - Storage pools are healthy.
  - SMB shares continue functioning.

## Initial Assessment

Access System>Shell and Verify the following before troubleshooting Docker:

### Network

- Web GUI accessible
- Correct IP address
- Gateway reachable
- Internet connectivity
- DNS resolution

Verify:

```bash
ping -c 4 <gateway>

ping -c 4 1.1.1.1

ping -c 4 google.com
```

> [!NOTE]
> Replace gateway with your router/gateway IP or subnet gateway IP, usually 192.168.1.1 or 192.168.xx.1 if on another subnet

Expected Result

- All tests successful

## Verify Interface Configuration

Check network configuration.

```bash
ip addr

ip route

networkctl status
```

Expected:

- Correct interface
- Correct subnet
- Correct default gateway

## Verify Docker

Check Docker status.

```bash
systemctl status docker
```

Expected:

```
Active: active (running)
```

Check existing containers.

```bash
docker ps -a
```

Expected:

Containers listed.

## Recovery Procedure

### Step 1

Restart Docker.

```bash
systemctl restart docker
```

Wait approximately 30 seconds.

### Step 2

Verify Docker restarted.

```bash
docker ps -a
```

Expected:

Containers are present.

### Step 3

Open

Apps

Attempt to start one application.

Example:

- Tailscale
- Mealie
- Jellyfin

Expected:

Application starts normally.

## Escalation

If applications still fail:

Inspect Docker logs.

```bash
journalctl -u docker
```

Look for:

- layer does not exist
- overlay2 errors
- mount failures

Only continue with Docker layer rebuild procedures if Docker restart does not resolve the issue.

## Root Cause

Docker occasionally maintains stale internal state following:

- extended power loss
- extended shutdown
- major network reconfiguration

Restarting Docker forces it to reload container metadata and application state.

## Validation

Successful recovery is confirmed when:

- Docker service is running
- Applications start normally
- Containers appear in docker ps
- Applications accessible via browser

## Lessons Learned

Always attempt a Docker service restart before rebuilding Docker storage.

A simple Docker restart may fully resolve application startup failures without requiring destructive recovery procedures.

## Revision History

| Version | Date | Description |
|----------|------|-------------|
| 1.0 | 2026-07-24 | Initial document created following network migration. |
