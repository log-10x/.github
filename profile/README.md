<p align="center">
  <img src="https://www.log10x.com/images/webclip.png" alt="Log10x" width="84">
</p>

<h1 align="center">Log10x</h1>

<p align="center"><strong>Log10x builds the 10x Engine: control log &amp; observability costs.</strong></p>

<p align="center">
  <a href="https://www.log10x.com">Website</a> &nbsp;·&nbsp;
  <a href="https://doc.log10x.com">Docs</a> &nbsp;·&nbsp;
  <a href="https://doc.log10x.com/faq/">FAQ</a> &nbsp;·&nbsp;
  <a href="https://doc.log10x.com/engine/launcher/dev/">Try it (free local CLI)</a>
</p>

---

Log10x cuts log costs before logs reach Splunk, Elastic, Datadog or CloudWatch. It makes events smaller on Splunk and self-managed Elasticsearch, and routes chosen lines to cheaper storage.

The 10x Engine runs inside the customer's own infrastructure, and log data never leaves the customer's environment. Log10x is the company. The 10x Engine is the product.

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. [Pricing](https://www.log10x.com/pricing)

### Three ways to cut the bill

Each one keeps every line.

- **Compact**: each line gets smaller with nothing lost, on Splunk and self-managed Elasticsearch and OpenSearch. Searches return the original text.
- **Tier down**: send chosen lines to the platform's own cheaper tier, such as Datadog Flex or CloudWatch Infrequent Access.
- **Offload**: write chosen lines to an S3 bucket the customer owns, and bring them back on demand.

Compare with [Cribl, Grepr and Tero](https://doc.log10x.com/faq/general/#comparisons).

### Start here

- [log10x-mcp](https://github.com/log-10x/log10x-mcp): ask an AI assistant such as Claude or Cursor what each log pattern costs.
- [Dev CLI](https://doc.log10x.com/engine/launcher/dev/): run the 10x Engine on a local log file and see its reduction ratio in minutes.
- [siem-check](https://github.com/log-10x/siem-check): see which dashboards and alerts use a log pattern before it is dropped. No account.

### Measured results

- [Log compaction measured on 15 public datasets](https://www.log10x.com/blog/log-compaction-measured/), with the commands to rerun it.
- [Splunk licence usage](https://github.com/log-10x/benchmarks/tree/main/splunk-license): the bytes Splunk counts for raw and for compact events.
- [benchmarks](https://github.com/log-10x/benchmarks): the data, configuration and results behind these figures.

### Repositories

| Repository | What it is |
|---|---|
| [splunk-app](https://github.com/log-10x/splunk-app) | Splunk app that expands compact events at search time ([Splunkbase 9866](https://splunkbase.splunk.com/app/9866)) |
| [elasticsearch-plugin](https://github.com/log-10x/elasticsearch-plugin) | The same for Elasticsearch 8.17 and OpenSearch 2.19 |
| [log10x-decoder-java](https://github.com/log-10x/log10x-decoder-java), [log10x-decoder-js](https://github.com/log-10x/log10x-decoder-js) | Decoder libraries for compact events |
| [log10x-format](https://github.com/log-10x/log10x-format) | Pattern ID format specification |
| [helm-charts](https://github.com/log-10x/helm-charts) | Reporter: what each pattern costs, before the SIEM ([deploy guide](https://doc.log10x.com/apps/reporter/deploy/)) |
| [terraform-aws-tenx-retriever](https://github.com/log-10x/terraform-aws-tenx-retriever) | Retriever: offloaded logs in S3, on demand |
| [homebrew-tap](https://github.com/log-10x/homebrew-tap) | Install on macOS with Homebrew |

### Integrations

The Receiver runs beside the existing forwarder ([deploy guide](https://doc.log10x.com/apps/receiver/deploy/)).

- **Forwarders**: Fluent Bit, Fluentd, Filebeat, Logstash, OTel Collector, Vector, Splunk UF, Datadog Agent
- **Log platforms**: Splunk, Datadog, Elastic, CloudWatch
- **Object storage**: S3 and S3-compatible stores

---

<sub><a href="https://www.log10x.com/pricing">Pricing</a> · <a href="https://doc.log10x.com">Documentation</a> · <a href="https://www.log10x.com">www.log10x.com</a></sub>
