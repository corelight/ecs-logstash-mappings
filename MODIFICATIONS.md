# Modification notice

This directory contains BSD-3-Clause-licensed content from
[`corelight/ecs-logstash-mappings`](https://github.com/corelight/ecs-logstash-mappings).
The upstream baseline is commit `3cfa5f9`. The original Corelight
license and copyright notices remain with the source.

The pack includes these local Corelight changes.

1. Added `3111-corelight-ecs-asset_classification-filter.conf` to close the
   upstream Logstash/direct-ingest gap for passive asset context.
2. Implemented the official exported `anomaly.log` and `first_seen.log`
   contracts, including arrays, item/baseline fields and all ten nearest-
   neighbor groups, and routed both to the dedicated `anomaly_detection`
   stream. Added sanitized parity fixtures. Sensor-internal `corelight_ad_*`
   logs are intentionally excluded because the sensor does not export them.
3. Added Corelight cloud and AWS VPC connection-field normalization matching
   the direct-ingest pipeline and the derivative dashboard schema.
4. Added automated preservation, ordering, routing, mapping, fixture-parity,
   and unresolved-variable tests, plus fresh-install, existing-deployment,
   verification, and rollback documentation.
5. Completed the Logstash mapping for all documented `suricata_corelight`
   fields, including explicit VLAN, ICMP, raw rule/reference/XFF, packet,
   payload, and printable-payload targets. Array-form alert metadata is joined
   before KV parsing while the original metadata array remains preserved.
6. Added Logstash parity filters for `yara_corelight` and
    `yara_error_corelight`, including file hashes, rule identity, UID/FUID and
    connection pivots, file-analysis source preservation, normalized scanner
    errors, independent data-stream routing, and explicit match/error tags.
7. Expanded cross-path contract tests to cover every official
    `asset_classification` field and retained the complete Suricata packet and
    payload projections. Documented that downloadable Smart PCAP is obtained by
    using the Suricata UID to locate the matching connection and then reading
    `conn.spcap_url`; `suricata.pcap_count` is not the PCAP link.
