# Kasa Monitoring Stack

A complete monitoring stack for TP-Link Kasa smart home devices using Prometheus and Grafana.

## Quick Start

```bash
# Optional: configure credentials and/or explicit device targets
cp .env.example .env
# edit .env if your devices need credentials or targeted polling

# Build the exporter image and start the full stack
docker compose up -d --build

# Open Grafana at http://localhost:3000 (admin/admin)
```

By default, the compose stack starts:

- `kasa-exporter` on port 9101
- Prometheus on port 9090
- Grafana on port 3000

On Linux, the exporter uses host networking so UDP discovery can find local Kasa devices automatically. On macOS/Windows Docker Desktop, LAN broadcast discovery may not work from containers; set `KASA_TARGETS` in `.env` with comma-separated device IPs, for example:

```bash
KASA_TARGETS=192.168.1.100,192.168.1.101
```

## Stop Services

```bash
docker compose down
```

## Services

| Service | URL | Description |
|---------|-----|-------------|
| Grafana | http://localhost:3000 | Visualization dashboards (admin/admin) |
| Prometheus | http://localhost:9090 | Metrics storage and querying |
| Kasa Exporter | http://localhost:9101 | Kasa device metrics exporter |

## Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Kasa Devices   │────▶│  Kasa Exporter  │────▶│   Prometheus    │
│  (Local Network)│     │   :9101         │     │   :9090         │
└─────────────────┘     └─────────────────┘     └────────┬────────┘
                                                         │
                                                         ▼
                                                ┌─────────────────┐
                                                │    Grafana      │
                                                │   :3000         │
                                                └─────────────────┘
```

## Configuration

### Kasa Exporter

The exporter is built from the repository `Dockerfile` and started by `docker compose`. It supports two polling modes:

```bash
# Discovery mode: leave KASA_TARGETS empty
KASA_TARGETS=

# Targeted mode: use explicit comma-separated IPs
KASA_TARGETS=192.168.1.100,192.168.1.101
```

Set `KASA_USERNAME` and `KASA_PASSWORD` in `.env` for devices using KLAP or TPAP authentication. Leave them empty for legacy XOR devices.

### Prometheus

Configuration: `monitoring/prometheus/prometheus.yml`

Default scrape interval is 15 seconds. Metrics are retained for 30 days.

### Grafana

- **Default credentials:** admin / admin
- **Datasource:** Auto-provisioned Prometheus datasource
- **Dashboards:** Auto-provisioned from `monitoring/grafana/provisioning/dashboards/`

## Dashboard

**Example:** [Live Dashboard Snapshot](https://snapshots.raintank.io/dashboard/snapshot/R9GNhEwQ4xoowZA2pFqgfoePy0jMJDgY?orgId=0&refresh=30s)

The included "Kasa Smart Home Devices" dashboard provides:

### Overview Section
- Total devices discovered
- Devices currently on
- Total power consumption
- Total energy consumed
- Scrape status and duration

### Power Consumption
- Real-time power per device (Watts)
- Power strip individual plug power
- Stacked total power consumption

### Energy
- Total energy consumed per device (Watt-hours)
- Energy per plug on power strips

### Voltage & Current
- Voltage monitoring (Volts)
- Current draw (Amps)

### Device State
- Relay on/off state timeline
- Device on-time duration
- Plug state for power strips

### Connectivity
- WiFi signal strength (RSSI in dBm)
- Cloud connection status
- Scrape success/failure per device

### Device Information
- Table view of all device metadata (model, IP, MAC, firmware versions)

## Metrics Reference

### Device Metrics

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `kasa_device_info` | Gauge | device_id, alias, model, ip, hw_ver, sw_ver, mac | Device metadata (always 1) |
| `kasa_device_relay_state` | Gauge | device_id, alias, model, ip | Relay state (1=on, 0=off) |
| `kasa_device_led_off` | Gauge | device_id, alias, model, ip | LED indicator (1=off, 0=on) |
| `kasa_device_rssi_dbm` | Gauge | device_id, alias, model, ip | WiFi signal strength |
| `kasa_device_on_time_seconds` | Gauge | device_id, alias, model, ip | Seconds since relay on |
| `kasa_device_updating` | Gauge | device_id, alias, model, ip | Firmware update status |
| `kasa_device_cloud_connected` | Gauge | device_id, alias, model, ip | Cloud connection status |

### Energy Metrics (devices with energy monitoring)

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `kasa_device_voltage_volts` | Gauge | device_id, alias, model, ip | Voltage in volts |
| `kasa_device_current_amps` | Gauge | device_id, alias, model, ip | Current in amps |
| `kasa_device_power_watts` | Gauge | device_id, alias, model, ip | Power in watts |
| `kasa_device_energy_watt_hours_total` | Gauge | device_id, alias, model, ip | Total energy in Wh |

### Per-Plug Metrics (power strips like HS300)

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `kasa_plug_voltage_volts` | Gauge | device_id, alias, model, ip, plug_id, plug_alias, plug_slot | Voltage per plug |
| `kasa_plug_current_amps` | Gauge | device_id, alias, model, ip, plug_id, plug_alias, plug_slot | Current per plug |
| `kasa_plug_power_watts` | Gauge | device_id, alias, model, ip, plug_id, plug_alias, plug_slot | Power per plug |
| `kasa_plug_energy_watt_hours_total` | Gauge | device_id, alias, model, ip, plug_id, plug_alias, plug_slot | Energy per plug |
| `kasa_plug_relay_state` | Gauge | device_id, alias, model, ip, plug_id, plug_alias, plug_slot | Relay state per plug |
| `kasa_plug_on_time_seconds` | Gauge | device_id, alias, model, ip, plug_id, plug_alias, plug_slot | On time per plug |

### Exporter Metrics

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `kasa_scrape_success` | Gauge | device_id | Last scrape success (1=ok, 0=fail) |
| `kasa_scrape_duration_seconds` | Gauge | - | Duration of last scrape cycle |
| `kasa_devices_discovered` | Gauge | - | Number of devices discovered |

## Importing the Dashboard

The dashboard JSON can be found at:
`monitoring/grafana/provisioning/dashboards/kasa-devices.json`

To import into an existing Grafana instance:
1. Go to Dashboards → Import
2. Upload the JSON file or paste its contents
3. Select your Prometheus datasource
4. Click Import

## Troubleshooting

### No devices discovered

1. Ensure Kasa devices are on the same network as the Docker host
2. Try using targeted mode with explicit device IPs
3. Check firewall rules allow UDP port 9999 (Kasa protocol)
4. Verify devices respond: `cargo run -p kasa -- discover`

### Grafana shows "No data"

1. Check Prometheus is scraping successfully: http://localhost:9090/targets
2. Verify kasa-exporter is running: http://localhost:9101/metrics or `docker compose ps`
3. Wait for at least one scrape interval (15s by default)

### Permission denied errors

On Linux, you may need to run Docker with appropriate permissions for host network mode.

## Volumes

Data is persisted in Docker volumes:
- `prometheus_data` - Prometheus time series data
- `grafana_data` - Grafana configuration and dashboards
