# AZ-104 practice questions with answers and explanations

10 original practice questions for **AZ-104: Azure Administrator**, each with the correct answer, a short explanation and links to the official documentation it is based on.

These questions are written from the official skills outline. They are not copied from the real exam and are not a substitute for the official study guide.

## Exam domains

| Domain | Weight |
| --- | --- |
| Manage Azure identities and governance | 20–25% |
| Implement and manage storage | 15–20% |
| Deploy and manage Azure compute resources | 20–25% |
| Implement and manage virtual networking | 15–20% |
| Monitor and maintain Azure resources | 10–15% |

Always check the current outline on the vendor's exam page before you book: weights and objectives change.

## Questions

Try each question before opening the answer.

### Question 1

*Domain: Manage Azure identities and governance*

During a bulk user import, several rows in the CSV file fail validation because the User Principal Name domain does not match any verified domain in the tenant. What is the most likely outcome?

- **A.** Only the rows with the invalid domain fail and are reported in a downloadable results file, while valid rows are created successfully
- **B.** The entire bulk import job is cancelled and no users are created
- **C.** The users are created but placed in a disabled state until the domain is verified
- **D.** The invalid rows are automatically corrected to use the tenant's default onmicrosoft.com domain

<details>
<summary>Show answer</summary>

**Correct answer: A**

The bulk create process validates each row independently; rows that fail (e.g., due to an unverified UPN domain) are skipped and listed in a downloadable results/error file, while all valid rows are still processed and created. B is wrong because the whole job does not abort on a per-row failure. C is wrong because failing rows are not created at all, not created-but-disabled. D is wrong because Entra ID does not silently rewrite UPN domains during import; it flags them as errors instead.

References:
- [Bulk create users - troubleshooting](https://learn.microsoft.com/en-us/entra/identity/users/users-bulk-add)
- [Official AZ-104 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)

</details>

### Question 2

*Domain: Monitor and maintain Azure resources*

Contoso needs to restore just a single file from a VM's backup recovery point, without restoring the entire disk or creating a new VM. Which Azure Backup restore option supports this?

- **A.** File Recovery, which mounts the recovery point as a local drive and lets you browse and copy individual files/folders
- **B.** Create a new VM restore, which always creates an entirely new virtual machine
- **C.** Replace existing VM restore, which overwrites the original VM's disks
- **D.** Restore disks only, which creates disks but no accessible file browsing

<details>
<summary>Show answer</summary>

**Correct answer: A**

File Recovery downloads a script that mounts the recovery point's disks as a local drive on a machine, letting the administrator browse the file system and copy out only the specific files/folders needed, without a full VM or disk restore. B is wrong: creating a new VM restores the entire VM, far more than a single file, and is unnecessary overhead for this need. C is wrong: replacing the existing VM overwrites production disks entirely, a drastic operation not needed for retrieving one file. D is wrong: restoring disks only creates new managed disks, which still requires attaching them to a VM to browse files, it's not the direct file-level recovery experience.

References:
- [Recover files from Azure virtual machine backup](https://learn.microsoft.com/en-us/azure/backup/backup-azure-restore-files-from-vm)
- [Official AZ-104 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)

</details>

### Question 3

*Domain: Manage Azure identities and governance*

Which of the following best distinguishes the scope of Azure RBAC role assignments from Microsoft Entra role assignments?

- **A.** Azure RBAC assignments can be scoped narrowly (down to a single resource), while Microsoft Entra role assignments are typically tenant-wide or scoped to administrative units
- **B.** Both role systems only support tenant-wide scope with no finer granularity
- **C.** Azure RBAC assignments can only be made at the management group level
- **D.** Microsoft Entra roles can be scoped to an individual virtual machine

<details>
<summary>Show answer</summary>

**Correct answer: A**

Azure RBAC supports a fine-grained scope hierarchy from management group down to an individual resource, while Microsoft Entra roles are generally tenant-wide, with administrative units providing a coarser mechanism to scope certain Entra roles to a subset of users/groups/devices. B is wrong, Azure RBAC clearly supports finer granularity than tenant-wide. C is wrong, Azure RBAC assignments can be made at many scopes, not only management group level. D is wrong, Microsoft Entra roles cannot be scoped to a specific Azure resource like a VM; that is an Azure RBAC concept.

References:
- [Administrative units](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/administrative-units)
- [Official AZ-104 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)

</details>

### Question 4

*Domain: Implement and manage virtual networking*

A subnet is defined as 10.5.4.0/28. How many IP addresses are available to assign to virtual machine NICs in this subnet?

- **A.** 16
- **B.** 11
- **C.** 13
- **D.** 8

<details>
<summary>Show answer</summary>

**Correct answer: B**

A /28 subnet has 16 total addresses (2^4). Azure always reserves 5 addresses in every subnet: the network address, the default gateway, two addresses reserved for Azure's internal DNS mapping, and the broadcast address. 16 - 5 = 11 usable addresses for NICs. C (13) would be the result of only subtracting 3 reserved addresses, which is incorrect for Azure. A (16) ignores reservations entirely. D (8) corresponds to a /29 subnet.

References:
- [Add, change, or delete a virtual network subnet](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-subnet)
- [Official AZ-104 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)

</details>

### Question 5

*Domain: Implement and manage virtual networking*

A company manages Azure Firewalls across several hub VNets in different regions and wants to define a consistent set of rules centrally and apply them across all firewalls, rather than configuring each one individually. What Azure capability supports this?

- **A.** Azure Firewall Policy, which can be created once and associated with multiple Azure Firewall instances for centralized rule management
- **B.** Azure Firewall does not support any form of centralized policy; each instance must be configured independently
- **C.** Azure Cost Management budgets
- **D.** Network Watcher Connection Monitor

<details>
<summary>Show answer</summary>

**Correct answer: A**

Azure Firewall Policy is a top-level resource containing NAT, network, and application rule collections (plus settings like threat intelligence and TLS inspection) that can be associated with multiple Azure Firewall instances, enabling centralized, consistent rule management across a multi-firewall, multi-region deployment, often paired with Firewall Manager for broader governance. B is false; this centralized policy capability exists precisely to avoid independent per-instance configuration. C and D are unrelated Azure services, dealing with cost tracking and connectivity monitoring respectively, not firewall rule management.

References:
- [Azure Firewall Policy overview](https://learn.microsoft.com/en-us/azure/firewall-manager/policy-overview)
- [Official AZ-104 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)

</details>

### Question 6

*Domain: Deploy and manage Azure compute resources*

You are creating a new Azure VM and want the OS disk to automatically benefit from both read and write caching to improve performance for a typical application workload. Which host caching setting should you select for the OS disk?

- **A.** Read/Write
- **B.** Read-only
- **C.** None
- **D.** Write-only (not a valid Azure caching option)

<details>
<summary>Show answer</summary>

**Correct answer: A**

Read/Write is the default and recommended host caching option for OS disks in most scenarios, providing the best balance of performance for typical read and write patterns. Read-only caching is recommended for data disks holding read-heavy workloads (e.g., database data files), not general OS disks. None disables caching, which can hurt performance unnecessarily for an OS disk. Write-only is not an option Azure offers for managed disk host caching (only None, Read-only, Read/Write).

References:
- [Managed disks overview](https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview)
- [Official AZ-104 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)

</details>

### Question 7

*Domain: Implement and manage storage*

By default, when you create a new Azure Storage account, which network access setting is applied?

- **A.** Public network access is enabled from all networks
- **B.** Public network access is disabled by default
- **C.** Only selected virtual networks can connect
- **D.** Only Private Endpoints are allowed

<details>
<summary>Show answer</summary>

**Correct answer: A**

By default, new storage accounts allow public network access from all networks (subject to authentication with keys, SAS, or Entra ID). Administrators must explicitly restrict access using the firewall (selected networks/IPs) or Private Endpoints if they want to limit connectivity. B is wrong because access is not disabled by default. C is wrong because selecting specific VNets is an opt-in restriction, not the default. D is wrong because Private Endpoints must be created and configured manually; they are not present by default.

References:
- [Official AZ-104 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)

</details>

### Question 8

*Domain: Implement and manage storage*

A company has a storage account with the firewall configured to allow access only from two specific public IP address ranges used by its on-premises offices. An application running in an Azure VM inside a VNet subnet also needs access to the storage account. What should you do to grant the VM access without exposing the storage account to the whole internet?

- **A.** Add a virtual network rule for the VM subnet after enabling a service endpoint for Microsoft.Storage on that subnet
- **B.** Set the storage account firewall to allow access from all networks
- **C.** Add the VM public IP address to the IP-based firewall rules
- **D.** Disable the storage account firewall temporarily

<details>
<summary>Show answer</summary>

**Correct answer: A**

To securely allow traffic from a specific VNet subnet, you enable the Microsoft.Storage service endpoint on that subnet and then add a virtual network rule on the storage account firewall for that subnet. Traffic then routes over the Azure backbone with the subnet's identity, not a public IP. B defeats the purpose of the firewall by opening it to the internet. C is unreliable because VM traffic to Azure services typically does not use a stable public IP in the way expected, and it does not leverage the more secure VNet integration. D is a bad security practice and unnecessary.

References:
- [Official AZ-104 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)

</details>

### Question 9

*Domain: Monitor and maintain Azure resources*

An administrator at Northwind Traders needs to write a Log Analytics KQL query that returns the average CPU percentage per computer, calculated in 15-minute intervals over the last 6 hours, from the Perf table. Which query accomplishes this?

- **A.** Perf | where TimeGenerated &gt; ago(6h) and CounterName == "% Processor Time" | summarize avg(CounterValue) by Computer, bin(TimeGenerated, 15m)
- **B.** Perf | where TimeGenerated &gt; ago(6h) | project Computer, CounterValue | order by CounterValue desc
- **C.** Perf | summarize avg(CounterValue) by Computer | where TimeGenerated &gt; ago(6h)
- **D.** Perf | where CounterName == "% Processor Time" | top 15 by CounterValue

<details>
<summary>Show answer</summary>

**Correct answer: A**

Option A correctly filters by time range and counter, then uses summarize avg() with bin() to bucket results into 15-minute intervals grouped by Computer, which is the standard KQL pattern for time-bucketed aggregation. B is wrong: it only projects and sorts raw values, no aggregation or time bucketing. C is wrong: 'where' after 'summarize' cannot filter on TimeGenerated because that column is no longer in the result set after aggregation. D is wrong: 'top 15' returns the 15 highest values, not a 15-minute time bucket, misinterpreting the requirement entirely.

References:
- [Get started with log queries in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/get-started-queries)
- [Official AZ-104 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)

</details>

### Question 10

*Domain: Deploy and manage Azure compute resources*

A company wants to protect an application from the failure of an entire Azure datacenter, not just a single rack. Which availability feature should they use to place VM instances in physically separate datacenters within the same region?

- **A.** Availability zones
- **B.** Availability sets
- **C.** Proximity placement groups
- **D.** Azure Bastion

<details>
<summary>Show answer</summary>

**Correct answer: A**

Availability zones are physically separate datacenters (each with independent power, cooling, and networking) within the same Azure region, protecting against a full datacenter-level failure. Availability sets only protect against rack/hardware-level failures within a single datacenter, not a full datacenter outage. Proximity placement groups are used to minimize network latency by co-locating VMs, the opposite goal of resiliency-driven separation. Azure Bastion is a secure remote-access service unrelated to availability architecture.

References:
- [Availability zones overview](https://learn.microsoft.com/azure/reliability/availability-zones-overview)
- [Official AZ-104 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)

</details>

## More practice

- [AZ-104 sample questions on the web](https://www.certifydeck.com/en/certifications/az-104/sample-questions), same format with instant feedback.
- [AZ-104 practice test and mock exam](https://www.certifydeck.com/en/certifications/az-104): 1019 questions across all domains. You can start free without an account.

## About

Maintained by [CertifyDeck](https://www.certifydeck.com/en), where I build these question banks. Found a mistake or an outdated answer? Open an issue and I'll fix it here and in the bank.

Questions and explanations are licensed under [CC BY 4.0](LICENSE). This project is not affiliated with or endorsed by the certification vendor; exam names and codes are trademarks of their owners.
