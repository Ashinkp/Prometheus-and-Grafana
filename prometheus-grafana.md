# Prometheus and Grafana

Monitoring a Linux server using two servers.

| Server | Runs | Port |
|---|---|---|
| Target Server | Node Exporter | 9100 |
| Monitoring Server | Prometheus | 9090 |
| Monitoring Server | Grafana | 3000 |

**Security group rules:** allow 9100 only from the Monitoring Server. Allow 9090 and 3000 only from your own IP.

## Part 1: Node Exporter (Target Server)

```bash
wget https://github.com/prometheus/node_exporter/releases/download/v1.13.1/node_exporter-1.13.1.linux-amd64.tar.gz
tar xvfz node_exporter-1.13.1.linux-amd64.tar.gz
sudo mv node_exporter-1.13.1.linux-amd64/node_exporter /usr/local/bin/
rm -rf node_exporter-1.13.1.linux-amd64*
sudo useradd --no-create-home --shell /bin/false node_exporter
sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter
sudo nano /etc/systemd/system/node_exporter.service
```

Paste into the file:

```ini
[Unit]
Description=Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter
curl -s http://localhost:9100/metrics | head -n 5
```

## Part 2: Prometheus (Monitoring Server)

```bash
curl -s http://<TARGET_PRIVATE_IP>:9100/metrics | head -n 5
sudo useradd --no-create-home --shell /bin/false prometheus
sudo mkdir -p /etc/prometheus /var/lib/prometheus
cd ~
wget https://github.com/prometheus/prometheus/releases/download/v3.17.0/prometheus-3.17.0.linux-amd64.tar.gz
tar xvfz prometheus-3.17.0.linux-amd64.tar.gz
cd prometheus-3.17.0.linux-amd64/
sudo mv prometheus promtool /usr/local/bin/
sudo chown prometheus:prometheus /usr/local/bin/prometheus /usr/local/bin/promtool
sudo chown -R prometheus:prometheus /etc/prometheus /var/lib/prometheus
cd ~ && rm -rf prometheus-3.17.0.linux-amd64*
sudo nano /etc/prometheus/prometheus.yml
```

Paste into the file:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node_exporter'
    static_configs:
      - targets: ['<TARGET_PRIVATE_IP>:9100']
```

```bash
sudo chown prometheus:prometheus /etc/prometheus/prometheus.yml
promtool check config /etc/prometheus/prometheus.yml
sudo nano /etc/systemd/system/prometheus.service
```

Paste into the file:

```ini
[Unit]
Description=Prometheus Monitoring System
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus/ \
  --web.listen-address=0.0.0.0:9090

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now prometheus
sudo systemctl status prometheus
```

Open `http://<MONITORING_PUBLIC_IP>:9090` and check **Status > Target health**. Both targets should be UP.

## Part 3: Grafana (Monitoring Server)

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https software-properties-common wget gnupg
sudo mkdir -p /etc/apt/keyrings/
wget -q -O - https://apt.grafana.com/gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
sudo nano /etc/apt/sources.list.d/grafana.list
```

Paste this single line:

```text
deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main
```

```bash
sudo apt-get update
sudo apt-get install -y grafana
sudo systemctl enable --now grafana-server
sudo systemctl status grafana-server
```

Open `http://<MONITORING_PUBLIC_IP>:3000` and log in with `admin` / `admin`, then set a new password.

- Add the data source: **Connections > Data sources > Prometheus**, URL `http://localhost:9090`, then **Save & test**.
- Optional dashboard: **Dashboards > New > Import**, ID `1860` (Node Exporter Full).

## Troubleshooting

```bash
sudo ss -tlnp | grep -E '3000|9090|9100'
sudo journalctl -u prometheus -n 30 --no-pager
sudo journalctl -u grafana-server -n 30 --no-pager
```
