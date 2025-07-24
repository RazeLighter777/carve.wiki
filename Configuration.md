# Canary CTF Engine Configuration Documentation

## Overview

The Canary service configuration file defines the structure and parameters for running Capture The Flag (CTF) competitions in an attack/defense format. This YAML configuration specifies competitions, teams, service boxes, automated checks, and scoring parameters.

## Root Structure

The configuration file has a single root element:

- `competitions`: Array of competition configurations

## Competition Configuration

Each competition in the `competitions` array supports the following parameters:

### Basic Settings

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | Yes | Unique identifier for the competition |
| `cidr` | string | No | CIDR block defining the competition network range (must be /16 if specified) |
| `duration` | integer | No | Competition duration in seconds |
| `admin_group` | string | No | Name of the OIDC admin group for competition management |
| `description` | string | No | Optional description of the competition |

### Infrastructure Settings

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `vtep_host` | string | No | VTEP (VXLAN Tunnel Endpoint) hostname for network virtualization |
| `dns_host` | string | No | DNS server hostname |
| `dns_upstream_service` | string | No | DNS upstream service for VTEP and carve-novnc-nginx |
| `redis.host` | string | Yes | Redis server hostname for caching/state |
| `redis.port` | integer | Yes | Redis server port (typically 6379) |
| `redis.db` | integer | Yes | Redis database number to use |

### Authentication & Registration

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `oidc_provider_name` | string | Yes | Name of the OIDC provider for authentication |
| `registration_type` | string | Yes | Registration method (`Join` or `OidcOnly`) |
| `identity_sources` | array | Yes | List of identity source types (`OIDC`, `LocalUserPassword`)*
| `create_default_admin` | boolean | No | Whether to create a default admin user |

### Operational Settings

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `restore_cooldown` | integer | No | Cooldown period in seconds before teams can restore boxes |

## Box Configuration

Boxes represent the service instances that teams must defend. Each box in the `boxes` array supports:

### Basic Box Properties

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | Yes | Unique identifier for the box |
| `hostname` | string | Yes | Hostname assigned to the box |
| `labels` | string | Yes | Label for grouping boxes (used by check selectors) |

### Resource Allocation

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `cores` | integer | No | Number of CPU cores allocated |
| `ram_mb` | integer | No | RAM allocation in megabytes |
| `backing_image` | string | Yes | Image source (supports NBD: `nbd://host:port` or qcow2 via NFS-like storage) |

### Example Box Configuration

```yaml
boxes:
  - name: web
    labels: http
    hostname: "web-server"
    cores: 2
    ram_mb: 2048
    backing_image: "nbd://qemu-nbd-debian:10809"
```

## Team Configuration

Teams are defined as simple objects in the `teams` array:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | Yes | Unique team identifier |

```yaml
teams:
  - name: team1
  - name: team2
```

## Check Configuration

Checks are automated tests that verify service availability and award points. Each check supports:

### Basic Check Properties

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | Yes | Unique check identifier |
| `description` | string | Yes | Human-readable description of the check |
| `interval` | integer | Yes | Check execution interval in seconds |
| `points` | integer | Yes | Points awarded for successful check |
| `labelSelector` | object | Yes | Selector defining which boxes to run the check against |

### Label Selectors

Label selectors determine which boxes a check applies to:

- `{}` - Empty selector applies to all boxes
- `"": "http"` - Applies to boxes with the "http" label
- `"": "db"` - Applies to boxes with the "db" label

### Check Types

#### HTTP Checks

Verifies web service availability and content.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `spec.type` | string | Yes | Must be `"http"` |
| `spec.url` | string | Yes | URL path to request |
| `spec.code` | integer | Yes | Expected HTTP status code |
| `spec.method` | string | Yes | HTTP method (`Get`, `Post`, etc.) |
| `spec.regex` | string | Yes | Regex pattern to match in response body |
| `spec.forms` | string | No | Optional forms to submit with the HTTP request |

```yaml
- name: http-example
  spec:
    type: http
    url: /index.html
    code: 200
    regex: "{{ team_name }}"
    method: Get
```

#### ICMP Checks

Tests network connectivity via ping.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `spec.type` | string | Yes | Must be `"icmp"` |
| `spec.code` | integer | Yes | Expected ICMP code (0 = success) |

```yaml
- name: icmp-example
  spec:
    type: icmp
    code: 0
```

#### SSH Checks

Verifies SSH service availability.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `spec.type` | string | Yes | Must be `"ssh"` |
| `spec.port` | integer | Yes | SSH port number |
| `spec.username` | string | Yes | SSH username (supports templating) |
| `spec.password` | string | No | SSH password (supports templating) |
| `spec.key_path` | string | No | Path to SSH private key file |

```yaml
- name: ssh-example
  spec:
    type: ssh
    port: 22
    username: "{{ username }}"
    password: "{{ password }}"
    # OR use key-based authentication:
    # key_path: "/path/to/ssh/key"
```

#### Nix/Script Checks

Executes custom scripts with package dependencies.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `spec.type` | string | Yes | Must be `"nix"` |
| `spec.timeout` | integer | Yes | Script execution timeout in seconds |
| `spec.packages` | array | No | List of required Nix packages |
| `spec.script` | string | Yes | Shell script to execute |

```yaml
- name: nix-mysql-example
  spec:
    type: nix
    timeout: 3
    packages:
      - mariadb
    script: |
      mysql -u {{ username }} -p{{ password }} -h {{ ip_address }} -e "SHOW DATABASES;"
```

## Flag Check Configuration

Flag checks are manual submission challenges that award higher points. Teams submit flags through a web interface, and the flags are placed on boxes through competition configuration scripts.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | Yes | Unique flag check identifier |
| `description` | string | Yes | Description of the flag challenge |
| `points` | integer | Yes | Points awarded for correct flag submission |
| `attempts` | integer | Yes | Maximum submission attempts allowed |
| `box_name` | string | Yes | Specific box where the flag is located |

```yaml
flag_checks:
  - name: test-flag-check
    description: "Checks for a specific flag in the /tmp directory of the 'web' box."
    points: 25
    attempts: 3
    box_name: web
```

## Template Variables

The configuration supports template variables in certain fields for checks:

- `{{ team_name }}` - Current team name
- `{{ username }}` - Team/user credentials
- `{{ password }}` - Team/user credentials  
- `{{ ip_address }}` - Box IP address
- `{{ hostname }}` - Box hostname
- `{{ box_name }}` - Box name

## Example Complete Configuration

See the provided configuration file for a complete working example with web, database, and authentication services configured for a 3-team competition.