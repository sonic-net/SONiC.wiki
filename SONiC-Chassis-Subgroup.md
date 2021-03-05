Missed any meeting? Find Chassis working group [Meeting Recordings](https://www.opencompute.org/wiki/Networking/SONiC) here. 

### Design docs for SONiC on Chassis: 

- **Architecture**
  - [Multi-ASIC support](https://github.com/Azure/SONiC/pull/644)
  - [Distributed VoQ Architecture](https://github.com/Azure/SONiC/blob/a9b221e3252e5ef3a45d18f615c23d3794f39a5b/doc/voq/voq_hld.md)

- **Control Plane**
  - [BGP Routing in Chassis](https://github.com/Azure/SONiC/blob/35d6f8d1a88a8f8b08237d6ec9f719e9c06a6758/doc/voq/bgp_voq_chassis.md)
 
- **Data plane Fabric**
  - [Distributed forwarding in a VOQ architecture HLD](https://github.com/Azure/SONiC/blob/e607a9f3e8e0cc77687acf7913b559210804cc65/doc/chassis/system-ports.md)
  - [Link aggregation](https://github.com/Azure/SONiC/blob/332ca53d938e0df24c78d76bcf1117d896ed2683/doc/voq/lag_hld.md)
  - Re-cycle port support for VoQ chassis


- **Monitoring, Diagnostic**
  - [Platform Monitoring for Chassis](https://github.com/Azure/SONiC/blob/4206c5420c4b63f1d2ec40b10d54adb27fc9d42a/doc/pmon/pmon-chassis-design.md)
  - [Fabric port support for Chassis](https://github.com/Azure/SONiC/pull/678)
  - [Everflow support](https://github.com/Azure/SONiC/pull/716/files)
  - Telemetry support for VoQ system - TBD
 
- **Operations and Manageability**
  - [Serial console management](https://github.com/Azure/SONiC/blob/126a4f7af8cadd8451b22bd80227c07c11452a63/doc/console/SONiC-Console-Switch-High-Level-Design.md)
  - Internal Management Network design

- **Failure Handling**
  -  FSI failure detection and System Objects convergence


- **Testing**
  - Chassis testing infrastructure - Refer table below

### Project Status:

| Feature  | HLD<br/>Review<br/> | Owner| Code<br>Review<br> Owner| Code<br>Review<br>Date | Code PR Status     |                                             
| ------------------ | -------------- | -----------|-----------| ----------------- | ----------------------------------------- | 
| [Distributed forwarding in a VOQ architecture HLD](https://github.com/Azure/SONiC/blob/e607a9f3e8e0cc77687acf7913b559210804cc65/doc/chassis/system-ports.md)<br>[HLD PR](https://github.com/Azure/SONiC/pull/622)- Merged | Reviewed    | Arista  | MSFT, Nokia | 9/09/2020| [5283](https://github.com/Azure/sonic-buildimage/pull/5283) - Merged |**All Merged**
| [Distributed VOQ architecture HLD](https://github.com/Azure/SONiC/blob/a9b221e3252e5ef3a45d18f615c23d3794f39a5b/doc/voq/voq_hld.md)<br>[HLD PR](https://github.com/Azure/SONiC/pull/639)-Merged <br>[HLD PR](https://github.com/Azure/SONiC/pull/689) - Merged<br>[HLD PR](https://github.com/Azure/SONiC/pull/694) - Merged | Reviewed | Nokia   | MSFT, Arista| 9/23/2020| **All Merged**<br>[380](https://github.com/Azure/sonic-swss-common/pull/380) - Merged<br>[657](https://github.com/Azure/sonic-sairedis/pull/657) - Merged<br>[725](https://github.com/Azure/sonic-sairedis/pull/725)-Merged<br>[1431](https://github.com/Azure/sonic-swss/pull/1431) - Merged<br>[5862](https://github.com/Azure/sonic-buildimage/pull/5862) - Merged<br>[2659](https://github.com/Azure/sonic-mgmt/pull/2659)-Merged|
| [Multi-ASIC support](https://github.com/Azure/SONiC/pull/644)<br>[HLD PR](https://github.com/Azure/SONiC/pull/644)-Merged  | Reviewed    | MSFT   | MSFT| Reviewed | **All merged** |
| [Platform Monitoring for Chassis systems](https://github.com/Azure/SONiC/blob/4206c5420c4b63f1d2ec40b10d54adb27fc9d42a/doc/pmon/pmon-chassis-design.md)<br>[HLD PR](https://github.com/Azure/SONiC/pull/646)-MergePending | Reviewed | Nokia  | MSFT, Arista| Reviewed | **All Merged**<br>[388](https://github.com/Azure/sonic-swss-common/pull/388) - Merged<br>[1145](https://github.com/Azure/sonic-utilities/pull/1145) - Merged<br>[124](https://github.com/Azure/sonic-platform-common/pull/124) -Merged<br>[97](https://github.com/Azure/sonic-platform-daemons/pull/97) - Merged<br>[5523](https://github.com/Azure/sonic-buildimage/pull/5523) - Merged<br>**Thermal Section 3.3.2**<br>[395](https://github.com/Azure/sonic-swss-common/pull/395)- Merged<br>[131](https://github.com/Azure/sonic-platform-common/pull/131) - Merged<br>[101](https://github.com/Azure/sonic-platform-daemons/pull/101)- Merged<br>[5624](https://github.com/Azure/sonic-buildimage/pull/5624)-Merged<br>**PSUD Section 3.3.1**<br>[104](https://github.com/Azure/sonic-platform-daemons/pull/104)-Merged<br>[136](https://github.com/Azure/sonic-platform-common/pull/136)- Merged<br> **Midplane Monitoring**<br>[1267](https://github.com/Azure/sonic-utilities/pull/1267) - Merged<br>[148](https://github.com/Azure/sonic-platform-common/pull/148) - Merged<br>[127](https://github.com/Azure/sonic-platform-daemons/pull/127) - Merge<br>[2695](https://github.com/Azure/sonic-mgmt/pull/2695)-Merged|
| [Routing/BGP for Chassis](https://github.com/Azure/SONiC/blob/35d6f8d1a88a8f8b08237d6ec9f719e9c06a6758/doc/voq/bgp_voq_chassis.md)<br>[HLD PR](https://github.com/Azure/SONiC/pull/674)-MergePending  | Reviewed | Arista   | Nokia, MSFT | Reviewed | [5622](https://github.com/Azure/sonic-buildimage/pull/5622) - Open<br>[5629](https://github.com/Azure/sonic-buildimage/pull/5629) - Open<br>|
| [Fabric Port support for SONiC](https://github.com/Azure/SONiC/blob/2e1f699a3ba1dbf88abeecb192f6bb5e390b8b8a/doc/chassis/fabric.md)<br>[HLD PR](https://github.com/Azure/SONiC/pull/668)-MergePending  | Reviewed    | Arista   | MSFT, Nokia| 10/30/2020| [1459](https://github.com/Azure/sonic-swss/pull/1459) - Open<br>[5569](https://github.com/Azure/sonic-buildimage/pull/5569) - **Open (New)**<br>[6185](https://github.com/Azure/sonic-buildimage/pull/6185) - **Open (New)** |
| [LAG Support for Chassis](https://github.com/Azure/SONiC/blob/332ca53d938e0df24c78d76bcf1117d896ed2683/doc/voq/lag_hld.md)<br> [HLD PR](https://github.com/Azure/SONiC/pull/697) - Open | Reviewed | Nokia   | MSFT, Arista | 11/30/2020 | [447](https://github.com/Azure/sonic-swss-common/pull/447) -Open<br>[1603](https://github.com/Azure/sonic-swss/pull/1603)- Open<br>[448](https://github.com/Azure/sonic-swss-common/pull/448)-Open<br> [6488](https://github.com/Azure/sonic-buildimage/pull/6488)-Open<br>[1605](https://github.com/Azure/sonic-swss/pull/1605)- Open|
| [Chassis infrastructure, T2 topologies and TC conversion](https://github.com/Azure/sonic-mgmt/blob/master/ansible/library/multi-asic_aware_module_requirements.md)<br>[HLD PR](https://github.com/Azure/sonic-mgmt/pull/2511)<br>[Supporting HLD PR](https://github.com/Azure/sonic-mgmt/pull/2347)| Reviewed | Nokia/MSFT  | Cisco, Arista | 10/30/2020 | [2245](https://github.com/Azure/sonic-mgmt/pull/2245) - Merged<br>[2417](https://github.com/Azure/sonic-mgmt/pull/2417) - Merged <br>[2638](https://github.com/Azure/sonic-mgmt/pull/2638/) - Merged<br>[5991](https://github.com/Azure/sonic-buildimage/pull/5991) - Open<br>[2511](https://github.com/Azure/sonic-mgmt/pull/2511)-Merged<br>[2813](https://github.com/Azure/sonic-mgmt/pull/2813) - Open|
| Inband port support for Chassis <br>[HLD PR](https://github.com/Azure/SONiC/pull/639)-Merged <br>[HLD PR](https://github.com/Azure/SONiC/pull/689) - Open<br>[HLD PR](https://github.com/Azure/SONiC/pull/694) - Merged  |  11/25/2020 | Nokia  | MSFT, Arista | TBD |[1602](https://github.com/Azure/sonic-swss/pull/1602)- Open <br> [6477](https://github.com/Azure/sonic-buildimage/pull/6477) - Open<br>[159](https://github.com/Azure/sonic-platform-common/pull/159) - Open<br>[145](https://github.com/Azure/sonic-platform-daemons/pull/145)- Open<br>[1363](https://github.com/Azure/sonic-utilities/pull/1363) - Open<br>[1568](https://github.com/Azure/sonic-swss/pull/1568)-Open |
| [Everflow Support](https://github.com/Azure/SONiC/blob/9c08b2f3f77230017c7035ceaf880746cb590d49/doc/voq/everflow.md)<br>[HLD PR](https://github.com/Azure/SONiC/pull/716/files) - Open | Reviewed | Arista | MSFT, Nokia | | [1530](https://github.com/Azure/sonic-swss/pull/1530) - Open|
| Recycle Port support<br>[HLD PR](https://github.com/Azure/SONiC/pull/742) - Open | 1/27/2021 | Arista | MSFT, Nokia | | |
| Mini-graph support | 2/2/2021 | Arista | MSFT, Nokia | | [5991](https://github.com/Azure/sonic-buildimage/pull/5991) - **Open (New)**<br>**Default Config**<br>[1228](https://github.com/Azure/sonic-utilities/pull/1228) - **Open (New)**|
| Inband Vlan | 2/8/2021 |Arista | MSFT, Nokia| | [1555](https://github.com/Azure/sonic-swss/pull/1555) - **Open(New)**|
| FSI failure detection and System Objects convergence | (Best-effort) 12/15/2020 | Nokia | MSFT, Arista | | |

### Chassis Testing Effort:

| Functional area  | Description | PR# | Owner  | Reviewed | PR Status     |                                             
| ------------------ | -------------- | -----------|-----------| ----------------- | --------------------- | 
| **Adapt testcases for SONiC Chassis**| Chassis Test Infrastructure | [2511](https://github.com/Azure/sonic-mgmt/pull/2511) |  Nokia| Yes|  Merged|
| | Implementation of multi-DUT and multi-ASIC as per PR 2347 | [2417](https://github.com/Azure/sonic-mgmt/pull/2417) |  Nokia| Yes|  Merged|
| | [multi-dut] - Sanity checks for multi-duts | [2478](https://github.com/Azure/sonic-mgmt/pull/2478) |  Nokia| Yes|  Merged|
| | Config_facts enhancements for multi-asic and support in SonicAsic | [2435](https://github.com/Azure/sonic-mgmt/pull/2435) |  Nokia| Yes|  Merged|
| | Test bgp facts - skip for supervisor card in a SONiC chassis | [2509](https://github.com/Azure/sonic-mgmt/pull/2509) |  Nokia| Yes|  Merged|
| | Adding module_utils to allow for common utilites that can be shared among ansible| [2623](https://github.com/Azure/sonic-mgmt/pull/2623) |  Nokia| Yes|  Merged|
| | Support for not all DUT ports connected to a fanout switch | [2517](https://github.com/Azure/sonic-mgmt/pull/2517) |  Nokia| Yes|  Merged|
| | Creategraph - Support comments and empty lines in the lab_devices and lab links csv files | [2547](https://github.com/Azure/sonic-mgmt/pull/2547) |  Nokia| Yes|  Merged|
| |Introduce basic T2 topology | [2638](https://github.com/Azure/sonic-mgmt/pull/2638) |  Nokia| Yes|  Merged|
| | Additional fixtures to filter DUTs as per specific test case needs | [2693](https://github.com/Azure/sonic-mgmt/pull/2693) |  Nokia| Yes|  Merged|
| | Support for gen-mg to work with multi-dut where VMs connect to only a single host and supervisor card| [2700](https://github.com/Azure/sonic-mgmt/pull/2700) |  Nokia| Yes|  Review in progress|
| |Optimizing dut selection fixtures in pytest_generate_tests | [2811](https://github.com/Azure/sonic-mgmt/pull/2811) |  Nokia| Yes|  Review in progress|
| |Making log analyzer fixture work with multiple DUTs in multi-dut testbed| [2809](https://github.com/Azure/sonic-mgmt/pull/2809) |  Nokia| No|  |
| **VOQ test plan** |VOQ test plan | [2659](https://github.com/Azure/sonic-mgmt/pull/2659) |  Nokia| Yes|  Review in progress|
| |System Initialization & Neighbor Lifecycle functional| [2826](https://github.com/Azure/sonic-mgmt/pull/2826) |  Nokia| No|  Need reviewers |
| |Neighbor & Router Interface lifecycle events | | Nokia | | |
| |Host IP Forwarding| | Nokia | | |
|**PMON Test plan**|PMON Test plan | [2695](https://github.com/Azure/sonic-mgmt/pull/2695) |  Nokia| Yes|  Merged |
||Framework for selecting pluggable components for sonic modular chassis, and CLI Tests | [2794](https://github.com/Azure/sonic-mgmt/pull/2794) |  Nokia| Yes|  Review in progress |
| |PMON API test cases| | Nokia | | |
| |Thermal CLI test case| | Nokia | | Need json file for sonic buildimage |
|**LAG Test plan** |LAG on Chassis Test case| | Nokia | | |
| |4 Test cases for LAG| | Nokia | | |
|**BGP on Chassis Test plan** || | Arista| | |
|**Fabric Test plan** || | Arista| | |
|**Everflow support Test plan** || | Arista| | |
|**Generate minigraph support** || | Arista| | |
|**T1 test case conversion** |test_interfaces.py, test_nbr_health.py, iface_namingmode and new DUT selection mechanism, ARP, Route, Syslog, Monit, read_mac, TechSupport, PortStat| [2813](https://github.com/Azure/sonic-mgmt/pull/2813)| Nokia| Yes| Review in progress |
| |LLDP| | Nokia | | |
| |FIB| [2860](https://github.com/Azure/sonic-mgmt/pull/2860)| Nokia  | | |
| | IpFwd| [2891](https://github.com/Azure/sonic-mgmt/pull/2891)| Nokia| | |
| | Drop Packets| [2868](https://github.com/Azure/sonic-mgmt/pull/2868)| MSFT | | |
| |System Health | | MSFT| | |
| |SNMP, TACACS| | Nokia | | |
| | Auto_restart, CRM| | Nokia | | |
| | PortChannel| | Nokia | | |
| |Platform tests - Legacy CLI and API| | Nokia | | |