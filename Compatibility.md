# Netbox Version Compatibility

PowerNetbox is tested against multiple Netbox versions to ensure broad compatibility.

## Supported Versions

| Netbox Version | Status | Notes |
|----------------|--------|-------|
| 4.4.x | ✅ Full Support | Primary development target |
| 4.3.x | ✅ Full Support | All 79 integration tests pass |
| 4.2.x | ✅ Supported | Works correctly with live instances |
| 4.1.x | ✅ Full Support | All 79 integration tests pass |
| 4.0.x | ⚠️ Untested | Should work, not in CI matrix |
| 3.x | ❌ Not Supported | Missing required API endpoints |
| 2.x | ❌ Not Supported | Missing required API endpoints |

**Minimum supported version: Netbox 4.1+**

## Compatibility Testing

PowerNetbox uses automated compatibility testing via GitHub Actions. The workflow tests against multiple Netbox versions using Docker images from [netboxcommunity/netbox](https://hub.docker.com/r/netboxcommunity/netbox).

### Test Matrix

The compatibility workflow runs 94 integration tests against each version:

```
Netbox 4.4.10: 94/94 tests passed ✅ (Primary target)
Netbox 4.4.9: 94/94 tests passed ✅
Netbox 4.3.7: 94/94 tests passed ✅
Netbox 4.2.9: Skipped ⚠️ (Docker image issue)
Netbox 4.1.11: 94/94 tests passed ✅
```

> **Note:** The Netbox 4.2.9 Docker image has a known issue where `/api/status/` returns null for version fields. This is a Docker image bug, not a PowerNetbox compatibility issue. Real Netbox 4.2.x instances work correctly.

## API Endpoint Changes

PowerNetbox handles API changes between Netbox versions automatically:

### Content Types / Object Types

| Netbox Version | Endpoint |
|----------------|----------|
| 4.4+ | `/api/core/object-types/` |
| 4.0-4.3 | `/api/extras/object-types/` |

The `Get-NBContentType` function automatically detects your Netbox version and uses the correct endpoint.

### Module Availability

| Module | Available Since |
|--------|-----------------|
| DCIM | All versions |
| IPAM | All versions |
| Virtualization | All versions |
| Circuits | All versions |
| Tenancy | All versions |
| Extras | All versions |
| Core | Netbox 3.5+ |
| VPN | Netbox 3.7+ |
| Wireless | Netbox 3.1+ |
| Users | Netbox 3.0+ |

## Running Compatibility Tests Locally

You can run the compatibility tests locally using Docker:

```bash
# Start Netbox with a specific version
export NETBOX_VERSION=v4.3.7-3.3.0
docker compose -f docker-compose.ci.yml up -d

# Wait for Netbox to be healthy
docker inspect --format='{{.State.Health.Status}}' powernetbox-netbox-1

# Run tests
$env:NETBOX_HOST = 'localhost:8000'
$env:NETBOX_TOKEN = '0123456789abcdef0123456789abcdef01234567'
Invoke-Pester ./Tests/Integration.Tests.ps1 -Tag 'Live'

# Cleanup
docker compose -f docker-compose.ci.yml down -v
```

### Available Docker Image Tags

| Netbox Version | Docker Tag |
|----------------|------------|
| 4.4.10 | `v4.4.10-x.x.x` (when available) |
| 4.4.9 | `v4.4.9-3.4.2` |
| 4.3.7 | `v4.3.7-3.3.0` |
| 4.2.9 | `v4.2.9-3.2.1` |
| 4.1.11 | `v4.1.11-3.0.2` |

## Reporting Compatibility Issues

If you encounter compatibility issues with a specific Netbox version:

1. Check this page for known issues
2. Try updating to the latest PowerNetbox version
3. [Open an issue](https://github.com/ctrl-alt-automate/PowerNetbox/issues) with:
   - Your Netbox version (`Get-NBVersion`)
   - PowerNetbox version (`Get-Module PowerNetbox`)
   - The specific function and error message
