# 🏛️ Course 4: System Administration & IT Infrastructure

> The services, systems, and routines that keep organizational technology running.

## 🛠️ The SysAdmin Mindset

System administration combines reliable service, controlled change, security, and clear documentation. The goal is to keep systems available and recoverable—not to promise perfect uptime.

- **Provisioning:** Prepare devices, accounts, and access for users.
- **Maintenance:** Patch systems, monitor capacity, and investigate alerts.
- **Change management:** Assess risk, plan a change, communicate it, and verify the result.
- **Continuity:** Prepare backups and recovery steps so important services can be restored after a failure.

## 🌐 Core Infrastructure Services

| Service | What it does | Example |
| --- | --- | --- |
| **DHCP** | Assigns IP configuration to clients automatically. | A laptop receives an address, gateway, and DNS server when it joins a network. |
| **DNS** | Resolves names to records such as IP addresses. | A client looks up the address for an internal file server. |
| **Directory service** | Stores identities and group membership for an organization. | Active Directory manages users, groups, and organizational units. |
| **Group Policy** | Applies configuration and security settings to Windows users and computers in a domain. | A policy configures screen-lock requirements. |
| **File / print service** | Shares files or printers with authorized users. | A team accesses a shared project folder. |
| **Web server** | Serves websites or web applications. | Apache and IIS are common web-server software. |

### 🔑 Identity and Directory Protocols

Active Directory is a directory service. LDAP is a protocol that can be used to query and modify directory information; authentication and directory services can use other protocols as well. Groups help administrators assign access consistently, and permissions on a resource determine what an account can do there.

## ☁️ Cloud and Virtualization

| Model | What the provider supplies | What the customer manages |
| --- | --- | --- |
| **IaaS** | Virtualized compute, storage, and networking. | Operating systems, applications, and much of the configuration. |
| **PaaS** | A managed platform for building or running applications. | Application code and data, plus platform settings exposed to the customer. |
| **SaaS** | A complete application accessed as a service. | User access, data, and service configuration. |

Hypervisors run virtual machines. **Type 1** runs directly on host hardware; **Type 2** runs on top of a host operating system. A VM is useful for isolated learning and testing, but snapshots and VM disks still need an appropriate backup plan.

## 💾 Reliability, RAID, and Backups

- **RAID:** Combines disks for performance, capacity, or redundancy, depending on the level. RAID can reduce downtime after some disk failures, but it does not protect against every cause of data loss.
- **Full backup:** Copies the selected data set.
- **Incremental backup:** Copies changes since the latest backup in the chain.
- **Recovery test:** A backup is only useful if the files or service can be restored. Test restores and document the steps.

> [!IMPORTANT]
> RAID is not a backup. Keep separate copies of important data and test that you can restore them.

## 🧪 Suggested Practice: A New Employee Cannot Open a Shared Folder

Walk through the evidence before changing access: confirm the user can reach the network, verify the account is active, check group membership, inspect the folder's permissions, and review relevant logs. Record the suspected cause and the smallest safe fix. This is a practice scenario, not a claim that the issue occurred in a real environment.

## 📝 My Take on Infrastructure

- **Documentation is Life:** If you change a setting and don't write it down, you're setting a trap for your future self. I use Obsidian to make sure I never have to solve the same problem twice.
- **The "Change" Rule:** Always patch and update in a sandbox/dev environment first. Production is sacred.
- **Automation:** Whenever I find myself doing a task for the third time, I start looking for a way to automate it with a script.

## ✅ Key Takeaways

- DHCP, DNS, directory services, and permissions work together to provide everyday IT services.
- Plan and document changes, then verify them in the environment where they are safe to test.
- RAID can improve resilience to some disk failures, but separate backups and tested restores protect recovery.
