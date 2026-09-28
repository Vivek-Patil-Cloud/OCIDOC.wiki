# OCI Migration Scenarios and Runbook

This guide covers four migration types. The main example below is **OCI to Azure**. It uses a company-style process: discover, estimate cost, design, build, test, approve, move, and support.

**Direction used here:** OCI is the source and Azure is the target. If the intended direction is Azure to OCI, change the source and target names throughout. For OCI to Azure, rollback means returning users to OCI; “fallback to Azure” would be the wrong direction.

A network connection only lets systems communicate. A separate migration tool or method must copy each server, application, and database.

## People involved

- **Application team:** prepares the application and checks that it works.
- **Database team (DBA):** copies databases and checks the data.
- **Cloud/network team:** builds Azure and OCI connectivity.
- **Security team:** approves access, encryption, and data handling.
- **QA team:** tests the system before users try it.
- **Business owner:** accepts the system for business use.
- **Change lead:** schedules the move and records the go/no-go decision.

## Company migration steps

1. **Discover:** list servers, applications, databases, data size, users, connections, owners, support contacts, and required downtime.
2. **Check cost and get approval:** map each OCI service to an Azure option. Estimate compute, storage, network, licenses, support, migration tools, and the cost of running both clouds during the move. Get budget approval before building.
3. **Agree recovery needs:** decide how long the service may be down and how much recent data the business could lose. Record the agreed limits and who can approve a change.
4. **Design Azure:** design the landing zone, identity, security, logging, backup, DNS, and network. Use a hub-and-spoke network if the company needs shared network services and separate application networks. Check IP ranges do not overlap.
5. **Build the target:** create and secure the Azure subscription, hub network, application spokes, test services, production services, backups, monitoring, and alerts.
6. **Connect environments:** choose and test a private connection or VPN. Confirm routes, ports, DNS, speed, encryption, and backup path. Connect on-premises networks separately if the applications need them.
7. **Copy and test in stages:** make an initial data copy, then send later changes with a supported tool while the source stays in use. Use approved masked or test data outside production.
8. **Run a practice move:** rehearse the steps, timing, data checks, traffic switch, support roles, and return-to-source plan before production.
9. **Hold go/no-go:** application, DBA, network, security, QA, and business owners confirm the checks pass. The change lead records the decision. Stop if any required check fails.
10. **Move production:** pause updates on OCI if needed, send the final changes, check the data, start the Azure service, and switch the application address or DNS.
11. **Support and close:** monitor the service with the teams and business users. Keep OCI available until Azure is accepted and the agreed return period ends. Remove old resources only after approval.

## Scenario 1 — Same cloud, same tenancy, different regions

**Example:** OCI US Ashburn (`us-ashburn-1`) to OCI US Phoenix (`us-phoenix-1`).

**Network:** If the two VCNs need private traffic, attach each VCN to a DRG (OCI network gateway) and connect their Remote Peering Connections (RPCs). Confirm both regions are enabled for the tenancy, then add routes and allow only required ports. The connection does not copy the application or data.

### Steps

1. Measure user delay and identify which application and database parts need to move.
2. Check target-region service availability, capacity, and non-overlapping IP ranges.
3. Build the target VCN, servers, storage, database, security, backup, and monitoring.
4. Configure the RPC only if the migration method needs private VCN-to-VCN traffic; test routes and ports.
5. Copy the data, send later changes, and test the application in the target region.
6. At the approved change time, pause source updates if needed, send the last changes, check the data, and switch users to the target.
7. If checks fail, return users to the source region. Reconcile any new data before switching back.

## Scenario 2 — Same cloud, different tenancies

**Example:** Move between Honda OCI and Hero OCI. Confirm which tenancy is the source and which is the target.

**Network:** If private traffic is needed, connect the DRGs with RPCs. Both tenancy owners must approve the connection and set the required OCI access policies. Share tenancy OCIDs and network details securely. Allow only the required routes and ports.

### Steps

1. Name the source and target tenancy, owners, regions, compartments, application, database, data owner, and IP ranges.
2. Get approval from both tenancy owners for the data move, access, date, and return plan.
3. Prepare the target tenancy, network, servers, database, encryption keys, security, backup, and monitoring.
4. Check that IP ranges do not overlap. If needed, configure the approved access policies and RPCs in both tenancies.
5. Test that only approved systems and ports can communicate.
6. Copy data and later changes using a method supported across the tenancies. Test the application and compare important data.
7. At cutover, both tenancy owners join the go/no-go check. Send final changes, check the data, start the target, and change DNS or the application address.
8. Keep the source available until the target is accepted. Remove temporary access after the move.

## Scenario 3 — OCI to Azure (inter-cloud)

**Example:** Move an OCI application to Azure to reduce dependence on one cloud provider.

**Network:** For supported region pairs, OCI Interconnect for Azure uses OCI FastConnect and Azure ExpressRoute. Check that the exact region pair is supported and that VCN and VNet IP ranges do not overlap. If it is not available, assess a network provider or VPN. Connect on-premises to Azure or OCI only if application dependencies require it; these are separate network paths.

### Project phases

#### 1. Discovery and cost approval

1. List OCI servers, databases, storage, application links, users, data size, data change rate, licenses, and support requirements.
2. Match each OCI service to an Azure service. Record changes needed for the operating system, database, application, identity, and monitoring.
3. Estimate Azure compute, storage, network, licenses, support, migration tooling, and the cost of running OCI and Azure at the same time.
4. Get the application, security, finance, and business owners to approve the design and budget.

#### 2. Architecture and landing zone

1. Design the Azure subscription and landing zone: user access, security rules, policies, logging, backup, monitoring, and support ownership.
2. Design the hub network and application spoke network(s). Plan address ranges, routes, DNS, firewall rules, and connections to on-premises systems.
3. Write down how long the application can be unavailable, how much data could be lost, and how the team will recover.
4. Review and approve the design before building.

#### 3. Build and connect

1. Build the Azure landing zone, hub network, and application networks.
2. Create development, test, QA, UAT, and production resources in the planned order.
3. Set up the OCI-to-Azure connection using supported FastConnect and ExpressRoute regions, or the approved alternative.
4. Test routes, DNS, required ports, speed, security, and backup connectivity. Test on-premises access separately if needed.

#### 4. Dev and test

1. The application and DBA teams deploy the application and database to the development/test environment.
2. Copy approved test data. Mask private or customer data before using it outside production.
3. Test sign-in, application functions, database queries, integrations, backups, alerts, and basic performance.
4. Fix issues before moving to QA.

#### 5. QA

1. The application and DBA teams refresh the QA data and prepare a test version of the application.
2. QA tests the main user journeys, reports, failures, security, and performance.
3. Record defects, fix them, and repeat the failed tests. QA signs off when required tests pass.

#### 6. UAT

1. Refresh UAT with business-approved data and deploy the release candidate.
2. Business users run their normal tasks and confirm results, reports, access, and integrations.
3. Record business approval. Do not schedule production cutover until UAT passes.

#### 7. Production readiness

1. Build the production application and database in Azure with approved size, access, security, backup, monitoring, and support.
2. Take and verify backups of the OCI source. Confirm the migration copy is healthy and the Azure target is ready.
3. Rehearse the production steps and the return-to-OCI plan. Tell users and support teams about the change window.
4. Confirm the final data check, DNS/traffic change, owners, and stop conditions.

#### 8. Cutover day

1. The change lead starts the call and confirms all owners are present.
2. Check the go/no-go list. Stop if a required owner is missing, a backup failed, the data copy has errors, or a key test failed.
3. Pause writes on OCI if required. Send the last data changes to Azure and confirm the copy is complete.
4. The DBA checks key records and application teams run agreed smoke tests.
5. The change lead gets business approval, starts the Azure production service, and switches DNS or user traffic to Azure.
6. Watch errors, user access, database health, and performance with all support teams.

#### 9. Return to OCI if needed

For this OCI-to-Azure plan, **the fallback is OCI**. If Azure fails agreed checks, stop the cutover or point users back to OCI. If users have already changed data in Azure, agree how to copy or reconcile those changes before reopening OCI for writes. Do not allow both systems to accept writes at the same time.

#### 10. Close the move

After business acceptance and the agreed support period, remove temporary network access, stop unused migration tools, and retire OCI resources only after data retention and owner approval.

## Scenario 4 — On-premises to cloud

**Example:** Replace old servers, upgrade applications, and size CPU, memory, storage, and possible GPU needs.

**Network:** FastConnect is a private connection for larger or more predictable needs. Site-to-Site VPN uses the internet and may fit a lab, smaller workload, or backup path. For important services, plan a second path and test it.

### Steps

1. List servers, age, CPU/memory use, storage, network use, operating system, application/database versions, owners, and dependencies.
2. Decide whether to move, upgrade, rebuild, replace, or retire each application. For GPU needs, check model, memory, drivers, region capacity, and quota.
3. Build the target network, servers, storage, database, access, security, backups, monitoring, and recovery plan. Check for overlapping IP ranges.
4. Set up FastConnect or VPN and test routes, ports, speed, security, and backup path.
5. Copy the application and data to the cloud. Test with a low-risk server before moving a group of production servers.
6. At cutover, send the last changes, check the data, start the target, and point users to it.
7. Keep the old system until the target is accepted and the return period ends.

## Go/no-go checklist

- [ ] Budget and design are approved.
- [ ] Target environment and network tests pass.
- [ ] Dev/test, QA, and UAT checks are complete and signed off.
- [ ] Production backup and data copy are healthy.
- [ ] Application, DBA, network, security, QA, business, and change owners are ready.
- [ ] Cutover steps, stop conditions, and return-to-source steps are clear.
- [ ] Business owner gives the go decision.

## Details to confirm

- This page assumes OCI is the source and Azure is the target. If the tutor intended Azure to OCI, reverse the direction and rollback destination.
- Confirm Azure and OCI regions, supported connection option, source/target IP ranges, application/database type, copy tool, change window, allowed downtime, and data-loss limit.