## # Publish all metrics to /metrics for Prometheus to scrape

# Publish all metrics to /metrics for Prometheus to scrape

[[outputs.prometheus_client]]

    ## Address to listen on.

    listen = "52.151.193.210:9273"


Need to updated below configuration in prometheus.yaml file.

  - job_name: 'telegraf'
    static_configs:
    - targets: ['40.90.230.22:9273']

## Alert rule for CPU Usage:

      - alert: Windows Redis_Container CPU usage

        expr: avg(irate(win_proc_Percent_Processor_Time[1m])) by (telegraf) * 100 > 0

        for: 1m

        labels:

          severity: critical

        annotations:

          title: Windows telegraf CPU usage great then 80%.

          description: Windows container {{ $labels.telegraf }} CPU usage on node great then 80%.


## ## Alert rule for Diskspace Usage:

      - alert: win_disk_Percent_Free_Space

        expr: win_disk_Percent_Free_Space{exported_instance="C:",host="5b9b93d48d4b",instance="40.90.230.228:9273",job="telegraf",objectname="LogicalDisk"} < 1

        for: 1m

        labels:

          severity: critical

        annotations:

          title: Windows telegraf Diskspace usage great then 90%.

          description: Windows container {{ $labels.telegraf }} CPU usage on node great then 90%.


## InstanceDown

  - name: alert_rules

    rules:

      - alert: InstanceDown

        expr: up == 0

        for: 1m

        labels:

          severity: critical

        annotations:

          summary: "Instance [{{ $labels.instance }}] down"

          description: "[{{ $labels.instance }}] of job [{{ $labels.job }}] has been down for more than 1 minute."





