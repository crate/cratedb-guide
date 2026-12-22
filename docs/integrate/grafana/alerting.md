(grafana-dashboard-alerting)=

# Alerting for the CrateDB Monitoring Dashboard

This tutorial shows you how to configure Prometheus to alert you when cluster health
deteriorates, a cluster or node stops responding, or error rates rise.

Prometheus evaluates [alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
using metrics from the CrateDB JMX Exporter, SQL Exporter and Node Exporter.
You can inspect alerts in Prometheus. To send notifications to your team,
configure [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) separately.

:::{note}
This tutorial requires CrateDB Enterprise. The alerting rules and supporting
files will be shared through a private repository. Its location is still to be confirmed.
:::

## Prerequisites

This setup supports self-managed CrateDB clusters that use Prometheus Node Exporter
for host metrics. Other deployments require changes to the configuration.

Before you start, follow the **Prometheus Node Exporter** instructions in the
[CrateDB Monitoring Dashboard](grafana-dashboard) guide. Include the **SQL Exporter**
setup, which is optional for the dashboard but required for alerting.

Check that Prometheus can scrape all three exporters and that the `cratedb_cluster`
label has the same value across them for your cluster.

## Configure SQL Exporter

The two additional collectors query CrateDB system tables. On the SQL Exporter
host, copy `ee_probe.collector.yml` and `ee_health.collector.yml` from the private
repository into `/etc/sql_exporter/`, alongside the already existing `sql_exporter.yml`.

In `/etc/sql_exporter/sql_exporter.yml`, check that the top-level `collector_files`
setting includes both files. The pattern from the dashboard guide already matches them.

```yaml
collector_files:
  - "*.collector.yml"
```

In the job for your CrateDB cluster (`db_targets` in the dashboard guide), add
`cratedb_ee_probe` and `cratedb_ee_health` to the existing `collectors` list.
Keep any collectors you already use. For example, if you started with the
`cratedb` collector, the updated list looks like this.

```yaml
collectors: [cratedb, cratedb_ee_probe, cratedb_ee_health]
```

Restart SQL Exporter to load the collectors.

```shell
sudo systemctl restart sql-exporter
```

## Set the expected number of nodes

Prometheus needs a baseline to detect missing nodes. The Node Exporter
[textfile collector](https://github.com/prometheus/node_exporter#textfile-collector)
exposes the expected node count as a static metric.

:::{caution}
Publish this metric on **one node per cluster**. If multiple nodes publish it,
Prometheus receives more than one value for the same cluster.
:::

1. On the selected node, check which directory Node Exporter reads from
   `--collector.textfile.directory`. If a directory is already configured, skip to step 2.

   Otherwise, create `/etc/node_exporter/textfile/`. On Ubuntu, add the flag
   to `ARGS` in `/etc/default/prometheus-node-exporter`. If you already use
   other flags, keep them inside the quotes alongside the new flag.

   ```shell
   ARGS="--collector.textfile.directory=/etc/node_exporter/textfile"
   ```

   Restart Node Exporter to apply the change.

   ```shell
   sudo systemctl restart prometheus-node-exporter
   ```

2. Set the value of `cratedb_ee_expected_nodes` the supplied `.prom` file to the expected number of
   CrateDB nodes in the cluster. Update this value whenever you intentionally scale the
   cluster up or down.
3. Copy the file to the directory from step 1. Make sure Node Exporter can read it.

In Prometheus, query `cratedb_ee_expected_nodes`. Check that you get
one time series for your cluster and that its value matches the expected node count.

## Load the Prometheus rules

On the Prometheus host, save the supplied rule file as
`/etc/prometheus/rules/cratedb_ee.rules.yml`. It contains the recording
rules that calculate intermediate metrics and the alerting rules that use them.

Add the file to the top-level `rule_files` list in your Prometheus configuration.
If an existing pattern already matches the file, skip this step.

```yaml
rule_files:
  - /etc/prometheus/rules/cratedb_ee.rules.yml
```

Validate the rules and configuration with [promtool](https://prometheus.io/docs/prometheus/latest/command-line/promtool/).
Use the configuration file your Prometheus service loads. The example assumes
`/etc/prometheus/prometheus.yml`.

```shell
promtool check rules /etc/prometheus/rules/cratedb_ee.rules.yml
promtool check config /etc/prometheus/prometheus.yml
```

Once both checks pass, reload Prometheus or restart the service.

```shell
sudo systemctl restart prometheus
```

## Verify the alerts

Open **Alerts** in Prometheus and check that the CrateDB alerting rules appear.
Expand a rule to inspect its expression and see which clusters or nodes have
pending or firing alerts.

To investigate an alert, check the threshold in the rule's `expr` field and
how long the condition must persist before the alert fires (`for`, if set).
Use the `cratedb_cluster` label to select the affected cluster in the
CrateDB Monitoring Dashboard and inspect the metrics around the time of the alert.

<!-- TODO: Link to the per-alert troubleshooting guidance once its location is confirmed. -->
