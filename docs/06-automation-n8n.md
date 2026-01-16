# Automation Engine (n8n "Flex")

## Automated Incident Response
To reduce manual overhead, we implemented **n8n** in a Docker container to act as an automation bridge.

### 1. Alert Trigger
Prometheus Alertmanager is configured to send a POST request to an n8n webhook URL when a service goes down.

**Alertmanager Config:**
```yaml
receivers:
  - name: 'n8n-webhook'
    webhook_configs:
      - url: 'http://192.168.1.30:5678/webhook/prometheus'
```

### 2. Workflow Logic
The n8n workflow ("Flex") performs the following:
1. **Webhook Ingest:** Receives the alert JSON.
2. **Parsing:** Extracts the `alertname`, `severity`, and target IP.
3. **Decision Tree:**
    - If `severity == "critical"`: Escalate to Discord immediately.
    - If `severity == "warning"`: Attempt automated fix.
4. **Automated Remediation:** n8n uses an **SSH Node** to log into the target VM and attempt to restart the failing service:
   ```bash
   sudo systemctl restart apache2
   ```
5. **Verification:** n8n waits 30 seconds and checks the service status again. If it fails, it escalates to the team via Discord.

## Discord Integration
We used the n8n Discord node to send formatted messages including logs and incident details to a private channel. This ensures that even if we are away from the dashboard, we are notified of high-priority issues.

### Engineer's Note: SSH Security
The SSH credentials used by n8n are stored securely within the n8n credential vault. We used a restricted service account on the target VMs with specific `sudo` permissions for service management only.
