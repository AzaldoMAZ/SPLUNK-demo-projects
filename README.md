# Splunk Search Fundamentals

Practice exercises in Splunk's Search Processing Language (SPL), documented with screenshots. This is the groundwork for the detection queries used in my [Splunk SOC Detection Lab](https://github.com/AzaldoMAZ/Splunk-SOC-Detection-Lab-) and [Phishing Analysis Lab](https://github.com/AzaldoMAZ/-Phishing-Analysis-Automated-Incident-Response-Lab-).

| Exercise | What it covers | Folder |
|---|---|---|
| Running basic searches | Index and sourcetype selection, time ranges, keyword and Boolean searches | [running basic searches](running%20basic%20searches/) |
| Fields and field extraction | Selecting and filtering on fields, extracting new fields from raw events | [Fields and field extraction](Fields%20and%20field%20extraction/) |
| stats, eval and timechart | Aggregating events, calculating new values, charting activity over time | [The stats ,eval command - timechart](The%20stats%20,eval%20command%20-%20timechart/) |

## Example queries

```spl
index=main sourcetype=access_combined status>=400
| stats count by status, clientip
| sort -count
```

```spl
index=main sourcetype=access_combined
| eval is_error=if(status>=400, 1, 0)
| timechart span=1h sum(is_error) AS errors
```

## Skills demonstrated

SPL searching and filtering · Field extraction · Statistical aggregation · Time-series visualisation
