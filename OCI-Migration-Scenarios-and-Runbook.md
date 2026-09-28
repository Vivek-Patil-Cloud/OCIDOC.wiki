# OCI Migration Scenarios and Runbook

Use this guide to move an application and its data into a new OCI location. It follows the way a company migration is usually run: plan, prepare, test, move in waves, check the result, and keep a way back.

A network link only connects the old and new environments. A separate tool or method must copy the servers, application, and data.

## People involved

- **Application owner:** confirms the application works and approves the move.
- **Cloud/network team:** prepares OCI, routes, firewalls, and connectivity.
- **Database/data team:** copies data and checks that it matches.
- **Security team:** checks access, encryption, and approvals.
- **Change lead:** sets the migration date, informs users, and records the go/no-go decision.

## Standard company migration steps

1. **Make an inventory.** List servers, applications, databases, data size, users, connections to other systems, owners, and support contacts.
2. **Choose the move plan.** For each item, decide to move it as-is, make small changes, rebuild it, or retire it. Pick the tool that supports that item.
3. **Set the limits.** Agree how much recent data could be lost, how long the service can be down, the planned migration date, and who can approve the move.
4. **Prepare OCI.** Create the target network, servers, storage, database, user access, security rules, backups, alerts, and DNS entries. Check that OCI has the needed service, size, and capacity.
5. **Connect the environments.** Set up and test the network path. Check routes, ports, speed, security, and backup path.
6. **Copy the data once.** Make the first full copy while the original service stays in use.
7. **Keep the copy current.** Use a supported tool to send later changes to OCI. Watch copy status, delay, errors, and capacity. Test OCI using safe test traffic; keep the original as the main copy.
8. **Practice the move.** Do a test run with a low-risk application. Check users, data, security, speed, alerts, backups, and the steps to return to the old system.
9. **Hold a go/no-go check.** The application, database, network, security, and business owners confirm they are ready. Stop if a required check fails.
10. **Switch over.** Tell users about the change. Stop or pause updates on the old system if needed, send the last changes, check the data, start the OCI service, and switch the application address or DNS.
11. **Watch the service.** Check logs, errors, user access, performance, and data for the agreed support period.
12. **Close the move.** Keep the old system available until the new one is accepted and the rollback period ends. Then remove old access and resources with owner approval.

## Scenario 1 — Same cloud, same tenancy, different regions

**Example:** OCI US Ashburn (`us-ashburn-1`) to OCI US Phoenix (`us-phoenix-1`). The reason may be user delay or a need to run closer to another service.

**Network:** If the source and target VCNs need to talk privately, attach each VCN to a DRG (OCI network gateway) and connect the Remote Peering Connections (RPCs). Check that the tenancy is set up to use both regions. Add routes and allow only the required ports. The RPC connects the networks; it does not copy the application or data.

### Steps

1. Measure the current delay users experience. Find out whether the application, database, or both need to move.
2. Check Phoenix capacity, service availability, IP ranges, and that the source and target network ranges do not overlap.
3. Prepare the Phoenix VCN, DRG, servers, storage, database, access, security, backups, and monitoring.
4. Set up RPCs only if the selected copy method or application needs private traffic between the VCNs. Confirm the link is connected and test the needed ports.
5. Copy the application and data to Phoenix. Keep the Ashburn system in use and send changes to Phoenix using a supported copy method.
6. Test the Phoenix application and compare important data with Ashburn. Measure user delay again. A private link cannot remove the physical distance between regions.
7. At the approved change time, pause updates on Ashburn if needed, send the last changes, check the data, start Phoenix, and point users to it.
8. If the checks fail, send users back to Ashburn. If users have already changed data in Phoenix, first make a safe plan to copy those changes back.

## Scenario 2 — Same cloud, different tenancies

**Example:** Move between the Honda OCI and Hero OCI tenancies. Confirm which one is the source and which one is the target.

**Network:** If private network access is needed, connect the DRGs with RPCs. The owners of both tenancies must approve and set up the required OCI access rules. Share the tenancy OCIDs and network details securely. Only allow the routes and ports needed for the move.

### Steps

1. Name the source and target tenancy, owners, regions, compartments, network ranges, application, database, and data owner.
2. Confirm both tenancy owners approve the move, data handling, access, change date, and rollback plan.
3. Prepare the target tenancy: user access, network, servers, storage, database, encryption keys, security rules, backups, and monitoring.
4. Check that network ranges do not overlap. If private network traffic is needed, configure the approved cross-tenancy access rules and connect the RPCs.
5. Test network access and confirm only approved ports and addresses can communicate.
6. Copy the data once, then send later changes using a method supported across the two tenancies. Watch for errors and delay.
7. Test the target application, user access, data, reports, backups, and alerts while the source is still the main service.
8. At the change window, both tenancy owners join the go/no-go check. Pause source updates if needed, send the last changes, check them, start the target, and change DNS or the application address.
9. Keep the source available during the agreed rollback period. Remove temporary access when it is no longer needed.

## Scenario 3 — Move from another cloud to OCI

**Example:** Move from a different cloud to OCI to reduce dependence on one provider. Fill in the source provider and regions before running this plan.

**Network:** Use a private cloud-to-cloud connection only if the provider and region pair are supported. Other choices may include a network partner or a site-to-site VPN. Check the connection, cost, speed, and copy tool for the exact source and OCI regions.

### Steps

1. List source cloud accounts, services, servers, databases, data size, data change rate, connections, licenses, costs, and service features in use.
2. Match each source service to an OCI service. Mark anything that needs code or configuration changes.
3. Choose a supported way to copy each server, database, and file set. Estimate the first copy time, daily changes, network speed, and transfer costs.
4. Build the OCI target and set up the approved network connection. Test routes, ports, security, speed, and backup connection.
5. Copy a test application and data set. Check that it works and that its data matches the source.
6. Move applications in small groups. Keep sending changes to OCI and watch for delays or errors.
7. For each group, get owner approval, pause updates if needed, send the last changes, check the data, start OCI, and point users to the new service.
8. If a group fails its checks, return users to the source using the tested recovery steps. Keep the old service until the target is accepted.

## Scenario 4 — Move from on-premises to OCI

**Example:** Replace old servers, upgrade applications, and size CPU, memory, storage, and possible GPU needs.

**Network:** FastConnect is a private connection for larger or more predictable needs. Site-to-Site VPN uses the internet and may fit a lab, smaller workload, or backup path. For important services, plan a second path and test it.

### Steps

1. List each server, age, CPU and memory use, storage, network use, operating system, application version, database, owner, and connections to other systems.
2. Decide whether to move each application as-is, upgrade it, rebuild it, replace it, or retire it. Record required downtime and support needs.
3. For GPU applications, check the GPU model, memory, software drivers, OCI region capacity, and quota before choosing the target size.
4. Build the OCI network and target servers, storage, database, access, security, backups, monitoring, and recovery plan. Check for overlapping network ranges.
5. Set up FastConnect or VPN. Test routes, ports, speed, security, and backup path from a test server.
6. Copy the application and data to OCI, then send later changes with a supported copy tool. Test application upgrades and connections while the old service stays in use.
7. Practice the change with a low-risk server. Confirm users can sign in, data is correct, backups work, alerts are healthy, and the rollback steps work.
8. At the approved change time, pause updates on the old system if needed, send the last changes, check the data, start OCI, and point users to OCI.
9. Watch the service with the application team. Keep the old server available until OCI is accepted and the rollback period ends.

## Before the change: go/no-go checklist

- [ ] The application and data owners are named.
- [ ] The target is ready and the test move passed.
- [ ] Data copy is healthy; there are no unresolved copy errors.
- [ ] Users have been told when the change will happen.
- [ ] The steps to pause updates and switch to OCI are written down.
- [ ] The checks to approve the new service are clear.
- [ ] The team knows when to stop and how to return to the old service.
- [ ] The change lead records the go/no-go decision.

## After the change

- [ ] Application owners confirm users and key functions work.
- [ ] Database/data owners confirm important records and reports match.
- [ ] Network and security teams confirm routes, access, and alerts are healthy.
- [ ] Support watches the service during the agreed period.
- [ ] The old service is removed only after approval and the rollback period ends.

## Details to fill in for this lab

- Scenario 2: confirm whether Honda or Hero is the source.
- Scenario 3: name the source cloud and both cloud regions.
- All scenarios: name the application/data, copy method, network ranges, allowed ports, change owner, change date, acceptable downtime, and rollback steps.