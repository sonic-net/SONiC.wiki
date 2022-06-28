# 202211 Features Tracking
Please scroll right to see additional information (SAI, Priority & Description)

Go back to [Roadmap Page](https://github.com/Azure/SONiC/wiki/Sonic-Roadmap-Planning)

| Feature| HLD<br/>Review<br/>Date | Test Plan Ready for Review ETA | Owner| Code<br>Review<br>Owner| Code<br>Review<br>Date | Test PR Ready for Review ETA | Design/<br>Code<br>Master<br>PR|SAI Change | Priority/Conf<br>(High/Low) | Description   | 
| ------ | ------- | -----|---------| ------------ | ------- |------- |------- |------|------|------|
| OSFP Transceiver monitoring |  | |Nvidia | |  | |  | | | Native support for 400G (8x50G PAM-4)  |
| RJ-45 |  | |Nvidia | |  | | [10299](https://github.com/Azure/sonic-buildimage/pull/10299); [2112](https://github.com/Azure/sonic-utilities/pull/2112); [2111](https://github.com/Azure/sonic-utilities/pull/2111); [2110](https://github.com/Azure/sonic-utilities/pull/2110) & [247](https://github.com/Azure/sonic-snmpagent/pull/247) | | | Native support for RJ-45. Support will be reflected in multiple repos: sonic-buildimage, sonic-utilities, sonic-snmpagent |
| Bulk counters |  | |Nvidia | Intel |  | 6/30/22 |  | Implementation of the SAI API: Get_Bulk_Stats [1352](https://github.com/opencomputeproject/SAI/pull/1352) | | Native support for 400G (8x50G PAM-4)  |
| Setting RIF loopback action to drop |  | |Nvidia | Intel |  | 5/31/22 |  | | | Add configuration field to RIF schema (Port, Vlan, and PortChannel) to set a packet loopback action.  |
| BGP Unnumbered config_db knobs |  | |Nvidia |  Intel/ <br>BRCM |  | |  | | | Modification to j2 templates to enable BGP Unnumbered configurations from config_db.json  |
| Reproducible SONiC web server population script <br> [HLD](https://github.com/orenreiss/SONiC/blob/7ed5fe4ac08c70fc2dbfd770264f6601f4be9732/doc/sonic-build-system/web_file_server_population_script.md) |  | |Nvidia | |  | | [976](https://github.com/sonic-net/SONiC/pull/976) | | | The file Server population script is a complementary utility for “SONiC reproducible build” and suppose to ease the process of downloading the web packages from an external file storage and uploading them to trusted file storage. |
| Syslog Source IP configuration |  | |Nvidia | | | 5/31/22 |  | | | Introduce capability to set the Source IP address. An extension to the available set Destination IP  |
| incremental port configuration update |  HLD ready | |Nvidia | |  | |  | | | a) Remove the logic to handle PORT configuration in portsyncd <br> b) Implement incremental configuration update in portmgrd |
| Systemd bootchart integration |  | |Nvidia | |  | 5/17/22 |  | | | systemd bootchart tool is a sampling based system profiler that is used to analyze boot up performance but not limited to and can be used to collect samples after the system is booted. |
| Make syslog log level configuration persistent |  | |Nvidia | |  | |  | | |   |
| Add syslog message rate limit configuration per container |  | |Nvidia | |  | |  | | |   |
| PINS GE Netlink <br> [HLD](https://github.com/sonic-net/SONiC/blob/d84acffa39f9481a4657bd08d08fb56812ad937b/doc/pins/Packet_io.md) | 6/14/2022 | |Intel | |  | | [978](https://github.com/sonic-net/SONiC/pull/978)  | | | User space library for accessing GE Netlink sockets for interfaces  |
| PINS SAI Generic Extensions |  | |Intel | |  | |  | | |   |
| PINS SAI.P4 enhancements for Layer2 support and VxLAN |  | |Intel | BRCM |  | |  | | |   |
| SRv6 uSID support in SONiC dataplane - uN, uA |  | |Intel | |  | |  | | |   |
| Build Time Improvement <br> [HLD](https://github.com/Kalimuthu-Velappan/SONiC/blob/be5fd7a8e4e26a83fed250e44dbe50b8a1abb746/doc/sonic-build-system/build-enhancements.md) |  | |BRCM | |  | | [942](https://github.com/Azure/SONiC/pull/942) - Merged | | | Combining build time improvement with build reproduceabilty and determinism, collectively as build time improvement HLD (local caching of debian pkg, python pkg, go pkg, docker image, git clone to avoid external download). Combine 20-25% time saving for full compilation  |
| Link Training <br> [HLD](https://github.com/ds952811/SONiC/blob/5b8291a3c2770b84ebb1827f037c123201cb4745/doc/port_link_training/port-link-training-design.md) |  | |BRCM | Nvidia |  | | [925](https://github.com/Azure/SONiC/pull/925) - Merged |  | | Link Training is a process by which the transmitter and receiver on a high-speed serial link communicate with each other in order to tune their equalization settings. In theory, link training enables automatic tuning of the finite impulse response (FIR) filter for each channel in ASIC to achieve the desired bit error rate (BER). In the SONiC system, the ODM vendors rarely provide pre-calibrated pre-emphasis for QSFP(DD) CR/KR modules, which could result in the link reliability issues. With this feature, both IEEE clause 72 and 93 will be activated to dynamically tune the transmitted signal to improve the link quality over the copper cables. This feature could be activated with or without AutoNeg.  |
| Auto Neg Enhancement <br> [HLD](https://github.com/ds952811/SONiC/blob/1cfa5041db5326c816725c487e73bfb77118c527/doc/port_auto_neg/port-auto-negotiation-design.md) |  | |BRCM | Nvidia |  | | [924](https://github.com/Azure/SONiC/pull/924) - Merged |  | | Autonegotiation is a signaling mechanism and procedure used by Ethernet over twisted pair or optical media by which two connected devices choose common transmission parameters, such as speed, duplex mode, and flow control. In the case of SONiC, this feature supports two different types of AutoNeg <br> 1. QSFP(DD) CR/KR modules: This feature provides autonegotiation support for speed, FEC and TX_FIR, the LinkTraining will always be activated when autonegotiation is enabled, and users could enable standalone-link-training to activate the clause 72/93 when autonegotiation is disabled. <br> 2. Native RJ45 ports of non-Gearbox design: This feature provides autonegotiation support for speed and duplex to the native RJ45 coppers if they're manageable by the SAI without external PHY drivers on the Gearbox. As of now, this is only applicable to the Broadcom HX5 platforms in the SONiC. (e.g. Accton AS4630, Dell N3248TE) |
| SNMP Enhancement |  | |BRCM | |  | |  | | | Enable ipv6 snmpd support. Generate coldStart/warmStart trap based on reboot reason to differentiate. Removed default SNMP community public for security. Add strerror to SNMP file open failure. There is a possibility for snmpd try to open a device file (for reading statistics) which is already deleted by other applications.  |
| Nbrmgrd Enhancements |  | |BRCM | |  | |  | | | On SVI interface, neighbor table entries could transition between Drop and Forward as the corresponding MAC entry ageout and re-learn. The enhancement in nbrmgrd is to send periodic ARP request or Neighbor solicitation. ARP reply or NA message in response to the request will reset MAC ageout and ARP/ND aging in kernel to prevent premature neighbor table entry state transition.  |
| gNMI interface for config	| 3/15/2022 | |MSFT | |  | |  | No | |   |
| ConfigDB 100% YANG model |  | |MSFT | |  | |  | | | Tables in ConfigDB have YANG model defined  |
| StateDB on YANG model	|  | |MSFT | |  | |  | | | Define YANG model for StateDB tables  |
| MMU incremental config update |  | |MSFT | |  | |  | | |   |
| BGP config incremental update	|  | |MSFT | |  | |  | | |   |	
| Structured message by streaming telemetry	<br> [HLD](https://github.com/sonic-net/SONiC/blob/9decb8c43b131fc9aeb1e28d8b55a548ae92248c/doc/event-alarm-framework/events-producer.md) | 6/7/2022 | |MSFT | |  | | [954](https://github.com/sonic-net/SONiC/pull/954) | | |   |
| Default value from SONiC YANG for configuration |  | |MSFT | |  | |  | | |   |
| General config CLI validation by YANG model		|  | |MSFT | |  | |  | | |   |
| DHCPv4 refactoring |  | |MSFT | |  | |  | | |   |
| Testbed v2 scale out	|  | |MSFT | |  | |  | | |   |
| Python 3.0 upgrade for testbed |  | |MSFT | |  | |  | | |   |
| Firmware upgrade infra |  | |MSFT | |  | |  | | |   |
| IPSec on vSwitch |  | |MSFT | |  | |  | | |   |
| Extended TeamD expire timer |  | |MSFT | |  | |  | | |   |
| Platform Integration Test, aka. PIT <br> [HLD](https://github.com/sonic-net/SONiC/blob/4c5192665dbb4a4a7c1a1d138db2f7772fbf38b4/doc/pit/Platform_Integration_Test_high_level_design.md) | 5/31/2022 | | Alibaba | |  | |  | | | Platform Integration Test, aka. PIT. PIT system concentrates on standardize and automate white-box switch hardware functionalities verification, along with their driver and firmware.  |
| Port-security |  | |BRCM | |  | |  | | |  Port-security is an L2 protection feature that allows you to control the maximum number of MAC addresses the switch learns on an interface. This is an important feature for Internet Exchange Points (IXP), commonly only one MAC address is allowed per interface or per interfance&vlan. The default behavior in case of a violation is to shut down that port. Alternatively, in case of a violation, the port could enter into a Protected mode, in that case, the packets or frames from the additional MAC address(es) are dropped.  |
| L2 IEEE 802.1Q Tunneling <br> [HLD](https://github.com/sonic-net/SONiC/blob/ab74bb25dc6afe6d39581c609bdbd0ce6f09f732/doc/L2_802.1q_Tunneling_Support_HLD/L2%20dot1q%20HLD.markdown) |  | | xFlow Research Inc | |  | | [912](https://github.com/sonic-net/SONiC/pull/912) | | | L2 DOT1Q (802.1Q) is an IEEE standard for tunnel encapsulation to support transport of different VLAN frames on the tunnel link.  |
| Dynamic Load Balancing (DLB) | Aug-22 | |Tencent | Intel | Sep-22 | |  | Yes | |   |
| Teamd warm-restart | Aug-22 | |Tencent | | Sep-22 | |  | No | |   |
| S3IP sysfs | Aug-22  | |Tencent | | Sep-22 | |  | No | |   |






