
# 🌐 Analyzing DNS Log Files Using Splunk SIEM

![SIEM](https://img.shields.io/badge/Focus-SIEM%20Analysis-blue)
![Splunk](https://img.shields.io/badge/Tool-Splunk%20Enterprise-black)
![Security](https://img.shields.io/badge/Domain-Network%20Security-red)
![Level](https://img.shields.io/badge/Level-Beginner-green)

## 📌 Introduction

The Domain Name System (DNS) translates human-readable domain names into IP addresses, allowing devices and applications to communicate across networks.

DNS logs provide valuable visibility into network activity. Security analysts can use them to identify unusual DNS queries, suspicious domains, unexpected DNS response codes, and potentially malicious communication patterns.

In this project, we use **Splunk SIEM** to ingest, search, and analyze a sample DNS log dataset. We will explore DNS activity using Search Processing Language (SPL), identify unusual patterns, and prepare a basic investigation report.

> [!IMPORTANT]
> This is a defensive security analysis exercise using historical sample data. Findings from the dataset are for learning purposes and should not be interpreted as evidence of current malicious activity.

---

## 🎯 Project Objectives

By completing this project, you will learn how to:

- Understand the structure and purpose of DNS logs.
- Download and prepare a sample DNS dataset.
- Upload DNS log files into Splunk.
- Configure and verify the appropriate source type.
- Search DNS events using SPL.
- Identify important DNS fields.
- Analyze frequently requested domains and query types.
- Investigate unusual DNS responses and query patterns.
- Identify domains that may require further security investigation.
- Create a basic DNS security analysis report.

---

## 🧰 Tools and Technologies

| Tool | Purpose |
|---|---|
| **Splunk Enterprise** | Log ingestion, searching, and security analysis |
| **Splunk Search & Reporting** | Running SPL queries and exploring events |
| **SecRepo DNS Dataset** | Historical DNS sample data |
| **Web Browser** | Downloading the sample dataset |
| **VirusTotal** | Optional domain reputation research |

---

## 📋 Prerequisites

Before starting, ensure that you have:

- A working Splunk Enterprise instance.
- Access to the Splunk Web interface.
- Basic familiarity with navigating Splunk.
- A sample DNS log file downloaded to your computer.
- Permission to access and analyze the system where Splunk is installed.

### Sample DNS Dataset

For this exercise, use the MACCDC2012 DNS log dataset provided by SecRepo.

🔗 **Dataset:** https://www.secrepo.com/maccdc2012/dns.log.gz

The compressed file contains historical DNS log data collected during the MACCDC2012 dataset.

> [!NOTE]
> The sample is historical network data, not a live DNS feed. Its timestamps and domain activity should be interpreted in the context of the original dataset.

---

## 🔄 Project Workflow

```mermaid
flowchart TD
    A["Download Sample DNS Logs"] --> B["Prepare DNS Log File"]
    B --> C["Open Splunk Web"]
    C --> D["Upload DNS Dataset"]
    D --> E["Configure Index and Sourcetype"]
    E --> F["Verify Indexed Events"]
    F --> G["Inspect DNS Log Structure"]
    G --> H["Identify and Extract Fields"]
    H --> I["Run SPL Queries"]
    I --> J["Investigate Unusual DNS Activity"]
    J --> K["Document Findings"]
```

---

# 🛠️ Practical Implementation

## Step 1: Download the Sample DNS Log File

Download the sample DNS log file from SecRepo:

🔗 https://www.secrepo.com/maccdc2012/dns.log.gz

Save the downloaded file in a location accessible from your computer.

The file is compressed using the GZIP format.

If your Splunk upload workflow cannot preview or process the compressed file as expected, extract it first using an archive utility such as 7-Zip or the appropriate GZIP utility.

After extraction, confirm that the resulting file contains readable log records.

### What to look for

Depending on the dataset format, DNS records may contain information such as:

| Field | Description |
|---|---|
| Timestamp | Time when the DNS event occurred |
| Source IP | IP address of the device initiating the query |
| Source Port | Port used by the requesting device |
| Destination IP | IP address of the DNS server |
| Destination Port | Port used by the DNS server |
| Query Name | Requested domain name |
| Query Type | DNS record type, such as A, AAAA, or MX |
| Response Code | DNS response status |
| Answers | DNS response records, when available |

> [!TIP]
> The actual field names depend on the DNS log format. Do not assume every field listed above exists in the downloaded file. Inspect the sample before creating searches.

---

## Step 2: Upload DNS Logs to Splunk

1. Open your Splunk Web interface.
2. Log in using your Splunk credentials.
3. Navigate to **Add Data**.
4. Select **Upload**.
5. Click **Select File**.
6. Browse to the downloaded DNS log file.
7. Select the file and proceed.

Splunk provides an upload workflow for adding files to its indexing system.

---

## Step 3: Configure the Source Type and Index

After selecting the file, review the data preview and input settings.

Configure the following:

| Setting | Example | Description |
|---|---|---|
| Host | `dns-lab` | Identifies the logical source host |
| Source Type | `maccdc_dns` | Custom label for this dataset |
| Index | `dns_lab` | Dedicated index for DNS analysis |

The index and sourcetype values above are examples. Use the same values consistently throughout your searches.

### Important: Understand the Log Format

The MACCDC2012 DNS dataset is based on network-monitoring logs. Before selecting a sourcetype, inspect the file and determine how its events are separated and how its fields are represented.

For example:

- Are events separated by new lines?
- Are fields separated by tabs?
- Does the file contain a `#fields` header?
- Are timestamps recognized correctly?
- Are multiple records being combined into one event?

If the data is tab-separated, you may need to configure an appropriate custom sourcetype and field extraction. Simply naming a sourcetype `dns` does not automatically make Splunk understand every DNS log format.

Review the preview carefully before continuing.

1. Confirm the event structure.
2. Verify timestamp recognition.
3. Confirm that individual records are separated correctly.
4. Select the intended index.
5. Review the settings.
6. Click **Submit**.

Official reference: https://help.splunk.com/en/splunk-enterprise/get-data-in/get-started-with-getting-data-in/10.0/how-to-get-data-into-your-splunk-deployment/upload-data

---

## Step 4: Verify the DNS Log Upload

After uploading the file, open **Search & Reporting**.

Run the following search:

```spl
index=dns_lab sourcetype=maccdc_dns
```

This search should return events from the uploaded dataset if the index and sourcetype were configured as shown above.

### Check the indexed events

```spl
index=dns_lab sourcetype=maccdc_dns
| head 20
```

Review the raw events and confirm that Splunk is displaying individual DNS records correctly.

You can also check the number of indexed events:

```spl
index=dns_lab sourcetype=maccdc_dns
| stats count AS total_dns_events
```

> [!WARNING]
> If the search returns no events, verify the selected index, sourcetype, upload status, and time range. Also check whether Splunk correctly recognized the event boundaries and timestamps.

---

# 🔍 DNS Log Analysis Using SPL

The following searches assume that the relevant fields have been extracted successfully.

The examples use common Zeek/Bro-style field names such as `id.orig_h`, `id.resp_h`, `query`, `qtype_name`, and `rcode_name`. Your dataset may use different field names.

## Step 5: Inspect Available DNS Fields

Before running detailed searches, identify the fields Splunk has extracted.

```spl
index=dns_lab sourcetype=maccdc_dns
| head 20
```

To review the fields available in your events:

```spl
index=dns_lab sourcetype=maccdc_dns
| fieldsummary
```

If fields are not extracted automatically, configure field extraction based on the actual log structure.

You can use Splunk's `rex` command to extract fields from raw event text using regular expressions.

For example, if your raw events contain a clearly identifiable `query=` value:

```spl
index=dns_lab sourcetype=maccdc_dns
| rex field=_raw "query=(?<query>[^\t ]+)"
| table _time query _raw
```

> [!NOTE]
> The regular expression above is only an example. It must match the actual structure of your log records. For tab-separated logs, proper delimiter-based field extraction is generally preferable to writing a separate regular expression for every field.

Official reference: https://help.splunk.com/en/splunk-enterprise/spl-search-reference/10.2/search-commands/rex

---

## Step 6: Search for DNS Events

Start by retrieving DNS events from your dedicated index.

```spl
index=dns_lab sourcetype=maccdc_dns
```

To display a small sample:

```spl
index=dns_lab sourcetype=maccdc_dns
| head 50
```

To display selected fields, assuming they exist:

```spl
index=dns_lab sourcetype=maccdc_dns
| table _time id.orig_h id.resp_h query qtype_name rcode_name
```

### What to investigate

- Which internal devices are generating DNS queries?
- Which DNS servers are receiving the queries?
- Which domain names are being requested?
- Which DNS query types are most common?
- Are there repeated failed DNS lookups?

---

## Step 7: Identify Frequently Requested Domains

Identify the most frequently requested domain names.

```spl
index=dns_lab sourcetype=maccdc_dns
| stats count AS query_count BY query
| sort - query_count
| head 20
```

### What this search does

- `stats count` counts matching DNS events.
- `BY query` groups events by requested domain.
- `sort - query_count` sorts domains from highest to lowest query count.
- `head 20` displays the first 20 results.

### Security relevance

Frequently requested domains may represent normal business services, popular websites, software updates, or internal applications.

However, unusually frequent queries to a particular domain may warrant further investigation.

---

## Step 8: Identify the Most Active DNS Clients

Find which source devices generate the highest number of DNS queries.

```spl
index=dns_lab sourcetype=maccdc_dns
| stats count AS total_queries BY id.orig_h
| sort - total_queries
| head 20
```

### Security relevance

Look for:

- Devices generating unusually high DNS traffic.
- A single device querying many unrelated domains.
- Devices repeatedly requesting nonexistent domains.
- Unexpected DNS activity from servers or infrastructure devices.

A high query count alone does not prove malicious activity. Compare the results with normal network behavior.

---

## Step 9: Analyze DNS Query Types

Identify the most frequently requested DNS record types.

```spl
index=dns_lab sourcetype=maccdc_dns
| stats count AS query_count BY qtype_name
| sort - query_count
```

Common DNS query types include:

| Query Type | Description |
|---|---|
| A | IPv4 address record |
| AAAA | IPv6 address record |
| MX | Mail exchange record |
| NS | Name server record |
| TXT | Text record |
| CNAME | Canonical name record |
| PTR | Reverse DNS lookup |

### Security relevance

Unusual query types or unexpected patterns may deserve investigation, particularly when they originate from devices that do not normally require them.

---

## Step 10: Investigate DNS Response Codes

DNS response codes help analysts understand how DNS requests were resolved.

If your dataset contains the `rcode_name` field, run:

```spl
index=dns_lab sourcetype=maccdc_dns
| stats count AS response_count BY rcode_name
| sort - response_count
```

Common response codes include:

| Response Code | Meaning |
|---|---|
| NOERROR | Successful DNS response |
| NXDOMAIN | Requested domain does not exist |
| SERVFAIL | DNS server failed to complete the request |
| REFUSED | DNS server refused the request |
| FORMERR | DNS query was malformed |

### Investigate NXDOMAIN Responses

```spl
index=dns_lab sourcetype=maccdc_dns rcode_name=NXDOMAIN
| stats count AS failed_queries BY id.orig_h query
| sort - failed_queries
```

### Security relevance

A large number of NXDOMAIN responses from one client may indicate:

- Typing mistakes or misconfigured applications.
- Broken software or services.
- Domain-generation algorithm (DGA) activity.
- Malware attempting to locate command-and-control infrastructure.

These are investigation leads, not proof of compromise.

---

## Step 11: Identify Potential DNS Query Spikes

Analyze DNS activity over time to identify unusual increases in query volume.

```spl
index=dns_lab sourcetype=maccdc_dns
| timechart span=5m count AS dns_queries
```

### What to investigate

- Sudden increases in DNS requests.
- Repeated bursts of queries from one client.
- Unusual activity outside expected business hours.
- Changes in query volume compared with a normal baseline.

> [!TIP]
> A historical dataset may contain event bursts that are normal for the original capture environment. Establish a baseline before classifying a spike as suspicious.

---

## Step 12: Identify Clients Querying Many Unique Domains

A device querying an unusually large number of unique domains may deserve additional investigation.

```spl
index=dns_lab sourcetype=maccdc_dns
| stats count AS total_queries dc(query) AS unique_domains BY id.orig_h
| sort - unique_domains
| head 20
```

### Security relevance

Potential explanations include:

- Normal browsing activity.
- Automated software or application behavior.
- DNS enumeration.
- Domain-generation algorithm activity.
- Malware-related communication.

Investigate the device, query frequency, domain characteristics, and surrounding network activity before reaching a conclusion.

---

## Step 13: Investigate Suspicious Domains

Once a domain has been identified for further investigation, search for its DNS events.

Replace the example domain with a domain observed in your dataset.

```spl
index=dns_lab sourcetype=maccdc_dns query="example.com"
| table _time id.orig_h id.resp_h query qtype_name rcode_name answers
```

### Domain reputation research

You can optionally use external threat-intelligence resources to investigate a domain.

| Resource | Purpose |
|---|---|
| [VirusTotal](https://www.virustotal.com/) | Review domain reputation and available security detections |
| [Cisco Talos Intelligence](https://talosintelligence.com/) | Review domain and IP reputation |
| [URLhaus](https://urlhaus.abuse.ch/) | Research URLs associated with malware distribution |
| [Google Safe Browsing](https://transparencyreport.google.com/safe-browsing/search) | Check available website safety information |

> [!WARNING]
> Reputation services can produce false positives and false negatives. Do not classify a domain as malicious based on one reputation result alone. Use multiple sources and supporting evidence.

---

# 📊 Additional DNS Investigation Queries

The following searches provide additional practice with SPL.

## 1. Top DNS Domains by Client

```spl
index=dns_lab sourcetype=maccdc_dns
| stats count AS query_count BY query id.orig_h
| sort - query_count
| head 30
```

## 2. DNS Query Activity by Client and Record Type

```spl
index=dns_lab sourcetype=maccdc_dns
| stats count AS total_queries BY id.orig_h qtype_name
| sort - total_queries
```

## 3. Find Domains Queried by Multiple Clients

```spl
index=dns_lab sourcetype=maccdc_dns
| stats dc(id.orig_h) AS unique_clients count AS total_queries BY query
| sort - unique_clients
| head 20
```

## 4. Review DNS Events for a Specific Client

Replace the example IP with an IP address observed in your dataset.

```spl
index=dns_lab sourcetype=maccdc_dns id.orig_h="192.168.1.10"
| table _time id.orig_h id.resp_h query qtype_name rcode_name
```

## 5. Identify Repeated Queries

```spl
index=dns_lab sourcetype=maccdc_dns
| stats count AS query_count BY id.orig_h query
| where query_count > 10
| sort - query_count
```

> [!NOTE]
> The threshold of 10 is an illustrative value for this exercise. A production detection should use an appropriate threshold based on traffic volume, time range, and normal network behavior.

---

# 🧪 Practical Exercises

Complete the following exercises to reinforce your understanding.

| Exercise | Task | Expected Learning Outcome |
|---|---|---|
| 1 | Upload the DNS dataset | Understand Splunk data ingestion |
| 2 | Verify indexed events | Confirm that data is searchable |
| 3 | Inspect available fields | Understand DNS log structure |
| 4 | Find the top requested domains | Identify frequently queried domains |
| 5 | Find the most active clients | Understand DNS traffic distribution |
| 6 | Analyze query types | Understand DNS record activity |
| 7 | Investigate NXDOMAIN responses | Identify repeated failed lookups |
| 8 | Analyze DNS traffic over time | Recognize unusual activity patterns |
| 9 | Research a suspicious domain | Practice threat-intelligence investigation |
| 10 | Prepare an analysis report | Document findings and evidence |

---

# 📝 DNS Analysis Report Template

After completing the exercises, document your observations.

## 1. Project Information

| Item | Details |
|---|---|
| Project | DNS Log Analysis Using Splunk SIEM |
| Dataset | MACCDC2012 DNS Logs |
| SIEM Platform | Splunk Enterprise |
| Analysis Type | DNS Traffic Analysis |
| Analyst | [Your Name] |
| Analysis Date | [Date] |

## 2. Analysis Summary

Describe the DNS dataset, the analysis performed, and the main observations.

## 3. Key Findings

| Investigation Area | Observation | Status |
|---|---|---|
| Top DNS Domains | [Document observations] | [Normal / Investigate] |
| Active DNS Clients | [Document observations] | [Normal / Investigate] |
| DNS Query Types | [Document observations] | [Normal / Investigate] |
| NXDOMAIN Responses | [Document observations] | [Normal / Investigate] |
| DNS Traffic Spikes | [Document observations] | [Normal / Investigate] |
| Suspicious Domains | [Document observations] | [Unverified / Investigate] |

## 4. Evidence

Include relevant evidence such as:

- Splunk search queries.
- Screenshots of search results.
- DNS event samples.
- Domain frequency results.
- DNS response-code statistics.
- Time-based DNS activity charts.
- External reputation research, including lookup dates.

## 5. Conclusion

Summarize the results of the DNS log analysis. Clearly distinguish normal observations, unusual patterns, and confirmed findings.

Do not label an event malicious unless sufficient supporting evidence exists.

---

# 🔐 Security Best Practices

When performing DNS log analysis:

- Use authorized datasets and systems.
- Protect DNS logs because they can reveal internal network activity.
- Restrict access to Splunk indexes and dashboards.
- Use appropriate retention policies for log data.
- Monitor unusual DNS query patterns.
- Investigate repeated failed DNS requests.
- Correlate DNS events with endpoint and firewall logs.
- Validate suspicious domains using multiple intelligence sources.
- Document investigation evidence and timestamps.
- Avoid treating an isolated anomaly as proof of compromise.

---

# ⚠️ Common Challenges and Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| No events returned | Incorrect index or sourcetype | Verify the upload settings |
| Events appear as one record | Incorrect event-breaking configuration | Review line-breaking settings |
| Fields are missing | Field extraction is not configured | Inspect raw events and configure extraction |
| Timestamps are incorrect | Timestamp parsing issue | Review timestamp recognition |
| Search returns too many events | Search scope is too broad | Specify the index and sourcetype |
| Domain search returns no results | Incorrect field name or value | Inspect available fields |
| Reputation lookup is inconclusive | Domain is not present in available feeds | Check additional sources and context |

---

# 📚 Key Concepts Learned

After completing this project, you should understand:

- The purpose of DNS logs in network security monitoring.
- How to upload historical log data into Splunk.
- The importance of indexes and sourcetypes.
- How to inspect raw events and extracted fields.
- How to use SPL commands such as `stats`, `sort`, `top`, `rex`, and `timechart`.
- How to identify frequently requested domains and active clients.
- How to investigate DNS response codes and unusual query patterns.
- How to use threat-intelligence resources during domain investigation.
- How to document findings in a structured security report.

---

# 🔗 Official Documentation and References

| Resource | Description |
|---|---|
| [Splunk Documentation](https://help.splunk.com/) | Official Splunk product documentation |
| [Splunk Upload Data](https://help.splunk.com/en/splunk-enterprise/get-data-in/get-started-with-getting-data-in/10.0/how-to-get-data-into-your-splunk-deployment/upload-data) | Uploading files into Splunk |
| [Splunk Source Types](https://help.splunk.com/en/splunk-enterprise/get-data-in/get-started-with-getting-data-in/10.6/how-to-get-data-into-your-splunk-deployment/assign-the-correct-source-types-to-your-data) | Understanding sourcetypes |
| [Splunk rex Command](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/10.2/search-commands/rex) | Extracting fields using regular expressions |
| [Splunk stats Command](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.1/search-commands/stats) | Aggregating search results |
| [Splunk top Command](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/10.0/search-commands/top) | Finding the most common field values |
| [SecRepo](https://www.secrepo.com/) | Security data sample repository |
| [VirusTotal](https://www.virustotal.com/) | Domain and IP reputation research |

---

## 🏁 Conclusion

DNS log analysis is an important part of network security monitoring. DNS activity can reveal communication patterns, unusual client behavior, repeated failed lookups, and domains that may require further investigation.

By using Splunk SIEM and SPL, security analysts can transform raw DNS logs into searchable events and meaningful investigative findings.

This project provides practical experience with log ingestion, field extraction, DNS traffic analysis, anomaly investigation, and security reporting.

**Keep practicing, investigate carefully, and always validate your findings with supporting evidence.** 🔐
