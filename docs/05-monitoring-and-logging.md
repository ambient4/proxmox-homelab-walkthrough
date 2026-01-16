# Observability Pipeline (Monitoring & Logging)

## 1. Metrics Collection (Prometheus & Grafana)
We deployed a centralized monitoring stack on the Ubuntu VM (`192.168.1.250`).

### Exporters
- **Prometheus Node Exporter:** Installed on Linux hosts to expose hardware and kernel metrics (port 9100).
- **Windows Exporter:** Installed as a service on Windows Server and Win10 guests (port 9182).

### Prometheus Configuration (`prometheus.yml`)
```yaml
scrape_configs:
  - job_name: 'linux-vm'
    static_configs:
      - targets: ['192.168.1.250:9100']

  - job_name: 'windows-vm'
    static_configs:
      - targets: ['192.168.1.10:9182', '192.168.1.20:9182']
```

### Visualization (Grafana)
We created a custom dashboard to monitor:
- **CPU Utilization:** Over time per VM.
- **Disk I/O Wait:** Essential for tracking bottlenecks on our single SATA HDD.
- **Memory Usage:** Tracking KSM savings and ballooning efficiency.

## 2. Centralized Logging (rsyslog)
Logs from all systems are forwarded to the Ubuntu server for central auditing.

### Server Configuration (`/etc/rsyslog.conf`)
Enabled the UDP/TCP syslog receiver:
```text
module(load="imudp")
input(type="imudp" port="514")

module(load="imtcp")
input(type="imtcp" port="514")
```

### Windows Log Forwarding
Since Windows does not natively support syslog, we used the **RSyslog Windows Agent**. It was configured to monitor the Security, System, and Application logs and forward them to `192.168.1.250:514`.

### Searching Logs
On the Ubuntu server, logs can be reviewed in real-time:
```bash
tail -f /var/log/syslog | grep "corp.local"
```
This provides a single pane of glass for security events across the entire lab.
