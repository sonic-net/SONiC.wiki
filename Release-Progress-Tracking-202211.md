# 202211 Features Tracking
Please scroll right to see additional information (SAI, Priority & Description)

Go back to [Roadmap Page](https://github.com/Azure/SONiC/wiki/Sonic-Roadmap-Planning)

| Feature| HLD<br/>Review<br/>Date | Test Plan Ready for Review ETA | Owner| Code<br>Review<br>Owner| Code<br>Review<br>Date | Test PR Ready for Review ETA | Design/<br>Code<br>Master<br>PR|SAI Change | Priority/Conf<br>(High/Low) | Description   | 
| ------ | ------- | -----|---------| ------------ | ------- |------- |------- |------|------|------|
| OSFP Transceiver monitoring | NA | NA |Nvidia | MSFT | NA | NA | [10317](https://github.com/sonic-net/sonic-buildimage/pull/10317)  |No | | Native support for 400G (8x50G PAM-4)  |
| RJ-45 | NA  | NA |Nvidia | MSFT, Dell | NA | NA | [1030](https://github.com/sonic-net/SONiC/pull/1030) ; [10299](https://github.com/Azure/sonic-buildimage/pull/10299); [2112](https://github.com/Azure/sonic-utilities/pull/2112); [2111](https://github.com/Azure/sonic-utilities/pull/2111); [2110](https://github.com/Azure/sonic-utilities/pull/2110) & [247](https://github.com/Azure/sonic-snmpagent/pull/247) | No | | Native support for RJ-45. Support will be reflected in multiple repos: sonic-buildimage, sonic-utilities, sonic-snmpagent |
| Bulk counters | Done | Done |Nvidia | MSFT, Intel | Done | 7/15/22 | [1009](https://github.com/sonic-net/SONiC/pull/1009) | Implementation of the SAI API: Get_Bulk_Stats [1352](https://github.com/opencomputeproject/SAI/pull/1352) | | Native support for 400G (8x50G PAM-4)  |
| Setting RIF loopback action to drop | Done | Done |Nvidia | MSFT, Intel | Done  | 5/31/22 | [1006](https://github.com/sonic-net/SONiC/pull/1006) | | | Add configuration field to RIF schema (Port, Vlan, and PortChannel) to set a packet loopback action.  |
| Syslog Source IP configuration | Done | Done |Nvidia | MSFT | Done | Done | [1002](https://github.com/sonic-net/SONiC/pull/1002) | No | | Introduce capability to set the Source IP address. An extension to the available set Destination IP  |
| Incremental port configuration update |  Done | NA |Nvidia | MSFT | Done | NA | [985](https://github.com/sonic-net/SONiC/pull/985)  | No | | a) Remove the logic to handle PORT configuration in portsyncd <br> b) Implement incremental configuration update in portmgrd |
| Systemd bootchart integration | Done  | NA |Nvidia | MSFT | Done |NA| [1001](https://github.com/sonic-net/SONiC/pull/1001) | | | systemd bootchart tool is a sampling based system profiler that is used to analyze boot up performance but not limited to and can be used to collect samples after the system is booted. |
| Make syslog log level configuration persistent | Done | NA |Nvidia | MSFT | Done | NA | [1041](https://github.com/sonic-net/SONiC/pull/1041) | No | |   |
| SRv6 uSID support in SONiC dataplane - uN, uA |  | |Intel | Cisco / Alibaba |  | | [1034](https://github.com/sonic-net/SONiC/pull/1034 )  | No | |   |
| Link Training <br> [HLD](https://github.com/ds952811/SONiC/blob/5b8291a3c2770b84ebb1827f037c123201cb4745/doc/port_link_training/port-link-training-design.md) | 7/19/2022 | |BRCM | Nvidia, Dell |  | | [925](https://github.com/Azure/SONiC/pull/925) - Merged; [1434](https://github.com/opencomputeproject/SAI/pull/1434); [1038](https://github.com/Azure/sonic-sairedis/pull/1038);  [2359](https://github.com/Azure/sonic-swss/pull/2359); [10025](https://github.com/Azure/sonic-buildimage/pull/10025); [2071](https://github.com/Azure/sonic-utilities/pull/2071) & [614](https://github.com/Azure/sonic-swss-common/pull/614)  | No | | Link Training is a process by which the transmitter and receiver on a high-speed serial link communicate with each other in order to tune their equalization settings. In theory, link training enables automatic tuning of the finite impulse response (FIR) filter for each channel in ASIC to achieve the desired bit error rate (BER). In the SONiC system, the ODM vendors rarely provide pre-calibrated pre-emphasis for QSFP(DD) CR/KR modules, which could result in the link reliability issues. With this feature, both IEEE clause 72 and 93 will be activated to dynamically tune the transmitted signal to improve the link quality over the copper cables. This feature could be activated with or without AutoNeg.  |
| Auto Neg Enhancement <br> [HLD](https://github.com/ds952811/SONiC/blob/1cfa5041db5326c816725c487e73bfb77118c527/doc/port_auto_neg/port-auto-negotiation-design.md) |  | |BRCM | Nvidia, Dell |  | | [924](https://github.com/Azure/SONiC/pull/924) - Merged, [1038](https://github.com/Azure/sonic-sairedis/pull/1038); [2359](https://github.com/Azure/sonic-swss/pull/2359); [2124](https://github.com/Azure/sonic-utilities/pull/2124); [614](https://github.com/Azure/sonic-swss-common/pull/614)  | NO | | Autonegotiation is a signaling mechanism and procedure used by Ethernet over twisted pair or optical media by which two connected devices choose common transmission parameters, such as speed, duplex mode, and flow control. In the case of SONiC, this feature supports two different types of AutoNeg <br> 1. QSFP(DD) CR/KR modules: This feature provides autonegotiation support for speed, FEC and TX_FIR, the LinkTraining will always be activated when autonegotiation is enabled, and users could enable standalone-link-training to activate the clause 72/93 when autonegotiation is disabled. <br> 2. Native RJ45 ports of non-Gearbox design: This feature provides autonegotiation support for speed and duplex to the native RJ45 coppers if they're manageable by the SAI without external PHY drivers on the Gearbox. As of now, this is only applicable to the Broadcom HX5 platforms in the SONiC. (e.g. Accton AS4630, Dell N3248TE) |
| BRCM KNET sflow psample API compliance upgrade | NA | NA |BRCM | MSFT | NA | NA | [11709](https://github.com/sonic-net/sonic-buildimage/pull/11709); [10](https://github.com/sonic-net/saibcm-modules/pull/10)  | No | | Update BRCM KNET sflow psample to use new psample definitions. Cleanup psample module from platform/broadcom   |
| SONIC YANG - VxLAN, SNMP | NA | |BRCM | MSFT | NA | | [7294](https://github.com/Azure/sonic-buildimage/pull/7294); [10828](https://github.com/Azure/sonic-buildimage/pull/10828) | No | | Added SONIC-YANG table definition and testcases for SNMP and VxLAN  |
| Bullseye Docker Migration - FRR, PDE, BRCM Platform, ICCPD | NA | |BRCM | MSFT | NA | | [10864](https://github.com/Azure/sonic-buildimage/pull/10864); [10836](https://github.com/Azure/sonic-buildimage/pull/10836); [30](https://github.com/Azure/sonic-platform-pdk-pde/pull/30); [11777](https://github.com/sonic-net/sonic-buildimage/pull/11777);  [12097](https://github.com/sonic-net/sonic-buildimage/pull/12097)  | No | | Bullseye docker upgrade for FRR, PDE, BRCM platform  |
| NPU MDIO Access Support and gbsyncd Enhancement |  | |BRCM | MSFT |  | | [1045](https://github.com/sonic-net/SONiC/pull/1045); [11303](https://github.com/Azure/sonic-buildimage/pull/11303); [1507](https://github.com/opencomputeproject/SAI/pull/1507); [1080](https://github.com/Azure/sonic-sairedis/pull/1080)  | Yes | | Improve gbsyncd to support various PAI lib and different external PHY mdio access methods  |
| PDDF QSFPs Low Power Mode Support | NA | NA |BRCM | MSFT | NA | NA | [11786](https://github.com/sonic-net/sonic-buildimage/pull/11786) | No | | Add low power mode get/set support for QSFP28 and QSFP+   |
| Build Time Improvement <br> [HLD](https://github.com/Kalimuthu-Velappan/SONiC/blob/be5fd7a8e4e26a83fed250e44dbe50b8a1abb746/doc/sonic-build-system/build-enhancements.md) |  | |BRCM | MSFT |  | | [942](https://github.com/Azure/SONiC/pull/942) - Merged, [10352](https://github.com/sonic-net/sonic-buildimage/pull/10352); [12000](https://github.com/sonic-net/sonic-buildimage/pull/12000); [12001](https://github.com/sonic-net/sonic-buildimage/pull/12001); [12005](https://github.com/sonic-net/sonic-buildimage/pull/12005) | | | Combining build time improvement with build reproduceabilty and determinism, collectively as build time improvement HLD (local caching of debian pkg, python pkg, go pkg, docker image, git clone to avoid external download). Combine 20-25% time saving for full compilation  |
| DHCPv4 refactoring |  | |MSFT | |  | |  | | |   |
| Structured message by streaming telemetry	<br> [HLD](https://github.com/sonic-net/SONiC/blob/9decb8c43b131fc9aeb1e28d8b55a548ae92248c/doc/event-alarm-framework/events-producer.md) | 6/7/2022 | |MSFT | |  | | [954](https://github.com/sonic-net/SONiC/pull/954) | | |   |
| PINS Runtime Configuration |  | | Google | |  | | [826](https://github.com/sonic-net/SONiC/pull/826) , [10499](https://github.com/Azure/sonic-buildimage/pull/10499) | No | | Enable P4Runtime container in the build and add appropriate schema in Config DB to enable/disable PINS  |
| PINS GE Netlink <br> [HLD](https://github.com/sonic-net/SONiC/blob/d84acffa39f9481a4657bd08d08fb56812ad937b/doc/pins/Packet_io.md) | 6/14/2022 | |Intel | MSFT, Google |  | | [978](https://github.com/sonic-net/SONiC/pull/978) | No | | User space library for accessing GE Netlink sockets for interfaces  |
| PINS Generic SAI Extensions |  | |Intel | |  | |  | | |   |
| Add syslog message rate limit configuration per container | Done | |Nvidia | Google |  | | [1049](https://github.com/sonic-net/SONiC/pull/1049) | No | |   |
| gNMI interface for config	| 3/15/2022 | |MSFT | Google, BRCM, Dell |  | | [996](https://github.com/sonic-net/SONiC/pull/996) | No | |   |
| Platform Integration Test, aka. PIT <br> [HLD](https://github.com/sonic-net/SONiC/blob/4c5192665dbb4a4a7c1a1d138db2f7772fbf38b4/doc/pit/Platform_Integration_Test_high_level_design.md) | 5/31/2022 | | Alibaba | Dell |  | | [1014](https://github.com/sonic-net/SONiC/pull/1014) | | | Platform Integration Test, aka. PIT. PIT system concentrates on standardize and automate white-box switch hardware functionalities verification, along with their driver and firmware.  |
| Switch Port Modes and VLAN CLI Enhancement <br> [HLD](https://github.com/sonic-net/SONiC/blob/ab74bb25dc6afe6d39581c609bdbd0ce6f09f732/doc/L2_802.1q_Tunneling_Support_HLD/L2%20dot1q%20HLD.markdown) |  | | xFlow Research Inc | |  | | [912](https://github.com/sonic-net/SONiC/pull/912) | | | L2 DOT1Q (802.1Q) is an IEEE standard for tunnel encapsulation to support transport of different VLAN frames on the tunnel link.  |
| S3IP sysfs | Aug-22  | |Tencent |BRCM | Sep-22 | | [1068](https://github.com/sonic-net/SONiC/pull/1068) | No | | S3IP sysfs introduces a design guide of white-box switch platform software.  |



### Deferred Features


| Feature| HLD<br/>Review<br/>Date | Test Plan Ready for Review ETA | Owner| Code<br>Review<br>Owner| Code<br>Review<br>Date | Test PR Ready for Review ETA | Design/<br>Code<br>Master<br>PR|SAI Change | Priority/Conf<br>(High/Low) | Description   | 
| ------ | ------- | -----|---------| ------------ | ------- |------- |------- |------|------|------|
| BGP Unnumbered config_db knobs | 9/13/2022 | |Nvidia |  Intel/ <br>BRCM |  | |  | | | Modification to j2 templates to enable BGP Unnumbered configurations from config_db.json  |
| Reproducible SONiC web server population script <br> [HLD](https://github.com/orenreiss/SONiC/blob/7ed5fe4ac08c70fc2dbfd770264f6601f4be9732/doc/sonic-build-system/web_file_server_population_script.md) |  | |Nvidia |MSFT |  | | [976](https://github.com/sonic-net/SONiC/pull/976) | No | | The file Server population script is a complementary utility for “SONiC reproducible build” and suppose to ease the process of downloading the web packages from an external file storage and uploading them to trusted file storage. |
| ECMP and LAG hashing and IP fields |  | |Nvidia | |  | |  | No | | Extend ECMP and LAG hashing IP fields configuration  |
| Neighbor Enhancement - Nbrmgrd ARP refresh for router port |  | |BRCM | |  | | [1043](https://github.com/sonic-net/SONiC/pull/1043) | No | | Current neighbor table entries in kernel may prematurely ageout while data forwarding happens in the Network Processor. nbrmgrd neighbor enhancement is to send periodic ARP request to reset MAC ageout and ARP aging in kernel to prevent premature state transition. Phase 1 adds capabilities to nbrmgrd, support ARP refresh for router ports  |
| Port-security |  | |BRCM | |  | |  | | |  Port-security is an L2 protection feature that allows you to control the maximum number of MAC addresses the switch learns on an interface. This is an important feature for Internet Exchange Points (IXP), commonly only one MAC address is allowed per interface or per interfance&vlan. The default behavior in case of a violation is to shut down that port. Alternatively, in case of a violation, the port could enter into a Protected mode, in that case, the packets or frames from the additional MAC address(es) are dropped.  |
| ConfigDB 100% YANG model |  | |MSFT | Dell |  | |  | | | Tables in ConfigDB have YANG model defined  |
| MMU incremental config update |  | |MSFT | Nvidia |  | |  | | |   |
| BGP config incremental update	| 9/15/2022 | |MSFT | |  | |  | | |   |	
| Default value from SONiC YANG for configuration |  | |MSFT | |  | |  | | |   |
| DHCPv4 refactoring |  | |MSFT | |  | |  | | |   |
| Testbed v2 scale out	|  | |MSFT | |  | |  | | |   |
| Python 3.0 upgrade for testbed |  | |MSFT | |  | |  | | |   |
| Firmware upgrade infra |  | |MSFT | |  | |  | | |   |
| IPSec on vSwitch |  | |MSFT | |  | |  | | |   |
| Extended TeamD expire timer |  | |MSFT |BRCM |  | | [1073](https://github.com/sonic-net/SONiC/pull/1073) | | |   |
| Dynamic Load Balancing (DLB) | Aug-22 | |Tencent | Intel, Nvidia | Sep-22 | |  | Yes | | The Dynamic Load Balancing (DLB) provides better performance than hash-based balancing.  |
| Teamd warm-restart | Aug-22 | |Tencent | | Sep-22 | | [1095](https://github.com/sonic-net/SONiC/pull/1095) | No | | Support ISSU for Teamd docker with LACP in fast/slow mode.  |
| StateDB on YANG model	|  | |MSFT |Dell |  | |  | | | Define YANG model for StateDB tables  |
| General config CLI validation by YANG model		|  | |MSFT | |  | | [1072](https://github.com/sonic-net/SONiC/pull/1072) | | |   |
















