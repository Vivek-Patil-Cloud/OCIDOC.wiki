# Real-Time OCI Migration Scenarios

This guide describes four migration patterns designed to keep source and target data synchronized during the move. “Real-time” here means continuous or near-real-time change replication. Actual replication lag, data-loss exposure (RPO), and downtime depend on the selected database, application, replication tool, network, and workload. Validate these targets before promising zero downtime.

## Real-time migration pattern

1. **Discover and set targets:** inventory dependencies and choose an acceptable RPO (maximum data loss) and RTO (maximum recovery time). Decide what “real-time” means for the workload and how lag will be measured.
2. **Build the target:** prepare compute/database, network, identity, security, DNS, backups, monitoring, and capacity. Confirm the source and target versions/configurations are compatible.
3. **Establish connectivity:** configure and test routes, security rules, bandwidth, latency, encryption, and redundancy. Connectivity moves replication traffic; it does not itself replicate data.
4. **Seed the target:** take an initial consistent copy, snapshot, backup, or bulk load. Keep the source authoritative during this step.
5. **Start continuous replication:** use a supported native replication, database log/CDC, storage replication, or application-level method. Track replication health, lag, errors, throughput, and target capacity.
6. **Validate while syncing:** compare records/checksums or application results, test reads against the target where safe, and rehearse failover and rollback without allowing conflicting writes.
7. **Cut over at a consistency point:** announce the window, stop or queue source writes as required, wait for replication lag to reach the agreed threshold, validate the final checkpoint, promote the target, then switch application endpoints/DNS.
8. **Monitor and close:** check errors, data consistency, performance, and user access. Keep the source recoverable for the approved rollback window. If rollback is needed after target writes begin, use a tested reverse-replication/failback plan to avoid split-brain or losing target-side changes.

## Scenario 1 — Same cloud, same tenancy, inter-region

**Example:** OCI US Ashburn (`us-ashburn-1`) to OCI US Phoenix (`us-phoenix-1`), driven by latency or regional placement.

**Connectivity:** When workloads need private communication across VCNs, use a DRG in each region and peer their Remote Peering Connections (RPCs). Subscribe the tenancy to both regions and configure reciprocal routes and narrowly scoped security rules. Service-native cross-region replication may use its own service path; verify whether RPC is needed for the chosen replication method.

### Steps

1. Measure baseline user-to-application and application-to-data latency. Identify which tiers and data must move, and whether all tiers should move together.
2. Confirm Phoenix service/shape availability, quotas, target capacity, region subscription, non-overlapping VCN CIDRs, and support for the chosen replication method.
3. Build the Phoenix target and attach the source and target VCNs to regional DRGs. Create and connect RPCs if private VCN-to-VCN traffic is required; confirm the RPC state is `PEERED`.
4. Configure routes, DNS resolution, security rules, encryption, bandwidth/throughput, and monitoring on both sides. Test replication-port connectivity and baseline latency.
5. Seed the target from a consistent source copy. Start supported ongoing replication and track lag, replication errors, and target resource pressure.
6. Run application tests in Phoenix without enabling conflicting writes. Reconcile sample records/checksums and measure user-path latency; inter-region peering does not remove physical distance.
7. At cutover, pause source writes if required, wait for the agreed lag/checkpoint, validate final consistency, promote the Phoenix workload, and change traffic/DNS.
8. Monitor against RPO/RTO and performance goals. If rollback is needed, direct traffic back only after reconciling any writes made in Phoenix or completing tested reverse replication.

## Scenario 2 — Same cloud, inter-tenancy

**Example:** OCI tenancy-to-tenancy (Honda OCI and Hero OCI; confirm source and target).

**Connectivity:** Use DRGs/RPCs for private VCN-to-VCN communication when needed. Both tenancy administrators must configure matching, least-privilege cross-tenancy IAM permissions. For cross-region peering, verify region subscriptions. Confirm whether the selected data replication service supports the chosen tenancy boundaries and target ownership model.

### Steps

1. Confirm source/target tenancy owners, tenancy OCIDs, regions, compartments, VCN CIDRs, data ownership, and approved replication duration.
2. Agree on RPO/RTO, replication method, ports, encryption, credentials, audit requirements, cutover authority, and rollback responsibility.
3. Prepare target tenancy IAM, networking, database/application resources, keys, backup, monitoring, and capacity. Ensure CIDRs do not overlap.
4. If private VCN-to-VCN connectivity is needed, create DRGs/RPCs and cross-tenancy IAM policies in both tenancies. Exchange the acceptor RPC OCID/region through an approved channel, establish the connection, and verify `PEERED` state.
5. Configure only approved routes and ports. Test allowed and disallowed traffic, replication authentication, throughput, and failover.
6. Seed the target and start supported ongoing replication. Monitor lag, errors, throughput, target capacity, and source impact; test target reads without allowing split-brain writes.
7. Coordinate both tenancy owners for cutover. Freeze/queue writes if required, wait for the agreed consistency checkpoint, validate, promote the target, and switch endpoints/DNS.
8. If the target fails acceptance, follow the tested failback plan. Remove temporary IAM permissions/routes after the transition unless continuing connectivity has an approved purpose.

## Scenario 3 — Inter-cloud migration

**Example:** Another cloud provider to OCI to reduce vendor lock-in. Source provider and regions are TBD.

**Connectivity:** Select a multicloud interconnect only when the exact provider and region pair are supported. Otherwise assess a network provider/colocation design or Site-to-Site VPN. Confirm the selected database, storage, and workload tools support continuous replication across these clouds. Interconnect is transport, not a migration/conversion service.

### Steps

1. Inventory source cloud services, regions, workloads, databases, data size/change rate, dependencies, egress limits/costs, licenses, and provider-specific features.
2. Map source services to OCI targets. Identify incompatible services/formats and decide whether to rehost, replatform, refactor, replace, or retire them.
3. Set RPO/RTO and select supported per-workload replication tools. Estimate initial seed duration, ongoing change rate, required bandwidth, egress cost, and cutover time.
4. Build the OCI landing zone, then configure the exact interconnect/VPN/partner path on both providers. Verify encryption, routes, redundancy, bandwidth, firewall rules, and replication endpoints.
5. Perform an initial consistent seed. Start ongoing replication/change capture, monitor lag and throttling, and adjust capacity/network limits before lag threatens the RPO.
6. Test target services, data consistency, identity, DNS, security, performance, and application behavior while the source remains authoritative.
7. Cut over in waves: freeze/queue writes where required, reach the agreed replication checkpoint, validate, promote, switch endpoints, and monitor.
8. Retain the source for the rollback window. If writes are accepted in OCI, use tested reverse replication/failback or an explicit reconciliation procedure before returning traffic to the source.

## Scenario 4 — On-premises to cloud

**Example:** Replace out-of-warranty servers, upgrade applications, and assess CPU, memory, storage, energy/operating costs, and possible GPU requirements.

**Connectivity:** Use FastConnect for dedicated, more predictable private connectivity when bandwidth/latency and business needs justify it. Site-to-Site VPN can fit a lab, smaller transfer, or backup path where internet-dependent performance is acceptable. Plan redundant paths for production and test failover.

### Steps

1. Inventory server utilization, OS/application/database versions, change rate, data volume, hardware support, dependencies, network paths, owners, and downtime tolerance.
2. Classify each workload and determine whether the application upgrade happens before or after migration. For GPU workloads, capture accelerator, memory, drivers/framework, quota, region capacity, and performance requirements.
3. Choose a supported continuous replication method per workload. For databases consider an appropriate database replication/CDC or migration tool; for servers/files/applications select a compatible replication or synchronization approach.
4. Design OCI target compute and storage, VCN/subnets, DRG, IAM, routes, DNS, security, backups, monitoring, and recovery. Resolve overlapping on-prem and OCI CIDRs.
5. Configure FastConnect or VPN, routing, bandwidth, encryption, firewalls, and redundant links as planned. Test throughput and packet loss with a non-production host.
6. Seed the target from a consistent copy and start ongoing replication. Track replication lag and errors, test upgrades and application dependencies, and confirm target capacity. Do not cut over if lag is increasing beyond the agreed RPO.
7. Rehearse the cutover and rollback. At migration time, quiesce or queue writes where required, wait for final sync, validate the checkpoint, promote OCI, and switch traffic/DNS.
8. Monitor service health and user experience. Keep source systems recoverable until the rollback window, acceptance, and data-retention requirements are complete.

## Cutover and rollback checklist

- [ ] RPO, RTO, consistency method, lag threshold, and replication owner are agreed.
- [ ] Initial seed completed and continuous replication is healthy.
- [ ] Replication lag is within threshold; no unresolved errors or capacity alerts.
- [ ] Data and application validation has passed on the target.
- [ ] Write freeze/queue behavior, final checkpoint, promotion, DNS/endpoint change, and owner approvals are documented.
- [ ] Rollback trigger and tested failback/reverse-replication plan are documented; split-brain writes are prevented.
- [ ] Source retention, backup, monitoring, and post-cutover support owners are confirmed.

**Lab inputs to fill in:** source/target details and replication technology for each scenario; target RPO/RTO and lag thresholds; source/target tenancy direction for Scenario 2; source cloud and region pair for Scenario 3; workload/data types, CIDRs, bandwidth, and cutover window.