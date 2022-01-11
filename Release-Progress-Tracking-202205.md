# 202205 Features Tracking
Please scroll right to see additional information (SAI, Priority & Description)

Go back to [Roadmap Page](https://github.com/Azure/SONiC/wiki/Sonic-Roadmap-Planning)

| Feature| HLD<br/>Review<br/>Date | Test Plan Ready for Review ETA | Owner| Code<br>Review<br>Owner| Code<br>Review<br>Date | Test PR Ready for Review ETA | Design/<br>Code<br>Master<br>PR|SAI Change | Priority/Conf<br>(High/Low) | Description   | 
| ------ | ------- | -----|---------| ------------ | ------- |------- |------- |------|------|------|
| NVGRE/GRE | Scheduled on 10/12 | |Nvidia | Intel/<br>Dell |  | | [869](https://github.com/Azure/SONiC/pull/869) |Yes| |NVGRE is a Layer 3 tunneling protocol that utilizes a standard GRE header to encapsulate a Layer 2 packet.   |
| System with zero port support| N/A | |Nvidia |Juniper | Jul 13:<br> ready | | [900](https://github.com/Azure/SONiC/pull/900) |No| | Allows to bring up system and finish the init flow |
| Align crmorch with sai_object_type_get_availability| N/A  |  |Nvidia | TBD | | |  |No<br>PR [942](https://github.com/opencomputeproject/SAI/pull/942) | |Will not require a new SAI API, but vendors will have to implement this API for using this functionality  |
| Move Nvidia syncd and pmon to debian11 |  Nvidia | |  |  | Jan 30 | |  | No | | |
| Dynamic Policy Based Hashing (edit flow) | Jan 30 | |Nvidia |  | | |  | No | | Dynamic policy based hashing with edit flow |
| counter delay via config_db and not via systemd | 30-Dec | NA | Nvidia |  | Feb 28  |NA |  | No | | |
| Route Flow counters (based on generic counters) |  | | Nvidia |  | Mar 15 | Mar 30 | | Yes [Need this API  implemented](https://github.com/opencomputeproject/SAI/blob/master/doc/SAI-Proposal-Generic-Counters.md) |  | | Pool of generic counters that can be attached to dynamic entries for a better visibility and debuggability|
| hostcfgd Redesign-split hostcfgd into multiple services | Jan 15 | NA | Nvidia |  | Mar 15 | NA | | No | | |
| Password Hardening |  | | Nvidia | MSFT |  | | [874](https://github.com/Azure/SONiC/pull/874/) | No | | a user password is the key credential used in order to verify the user accessing the switch and acts as the first line of defense in regards to securing the switch. The complexity of the password, it's replacement capabilities and change frequency define the security level of the first perimeter of the switch. Therefore - in order to further improve and harden the switch - a secure mechanism is required to enforce PW policies. |
| Queue statistics based on queue configurations and not max | NA | | Nvidia | MSFT | Jan 30 | |  | No | | Performance optimization to query only relevant queue in MC aware mode (8-15 are unused)|
| Add system date row to ‘show version’ | NA | | Nvidia |  | Feb 28 | |  | No | | Provide a baseline to improve debug flows |
| Command for showing specific MAC from DB | NA | | Nvidia  |  | Jan 30 | |  | No | | show mac –verbose fetches the whole FDB table When we have large table of Mac the respond will take very long time |
| Event-mgmt Infra <br> ***Deferred from 202111*** |  Reviewed on  Apr 27 - require a reviewer to sign-off | |Dell | BRCM | July 13 - ready for review | | [761](https://github.com/Azure/SONiC/pull/761)  | No | | A centralized framework for applications in SONiC network operating system to raise “events” and store them for NBIs to consume.|
| Klish CLI for show-tech support <br> [HLD](https://github.com/Azure/SONiC/blob/d0986fb74c0210bb4661ede3674ca2a7eb367432/doc/mgmt/SONiC%20Management%20Framework%20Show%20Techsupport%20HLD.md) <br> ***Deferred from 202111*** | Apr 6 |  | DELL | MSFT | Jun 30 |  | [756](https://github.com/Azure/SONiC/pull/756) | No | | Klish CLI for show-tech support using the new mgmt.-infra framework  |
| Storm Control (BUM) <br> [HLD](https://github.com/Azure/SONiC/blob/453ca2acb11ef551cd7b859705f7bf6234ad9b5f/doc/bum_storm_control/bum_storm_control_hld.md) <br> ***Deferred from 202111***| Apr 6 | | BRCM | MSFT/<br>Innovium | Apr 10 | | [441](https://github.com/Azure/SONiC/pull/441) - Merged |No|  | Independently rate limit ingress Broadcast, Multicast and Unknown Unicast traffic on a bits-per-second basis. IS-CLI configuration<br> |
| CMIS Diagnostics <br> [HLD](https://github.com/Azure/SONiC/blob/d1633130fa192d99eaa9cc32d9eb6087f45e64e1/doc/sfp-cmis/cmis.md)  <br> ***Deferred from 202111*** | Reviewed on 10/5| | BRCM|Dell | 10/29/2021 |  | | <br> [876](https://github.com/Azure/SONiC/pull/876) | No | | Introduce the CMIS4 transceiver-specific diagnostic test to help users narrow down the root cause of link failures. Scope of the change: <br><br> 1) sonic-platform-daemons/sonic-xcvrd: Add a new subprocess to subscribe CMIS diag requests and either update DIAG control or post the test result to the RedisDB. <br> 2) sonic-platform-common/sonic_platform_base: Add a generic QSFPDD/CMIS4 parser/handler to sfp_standard. [sfp_standard.py]py <br> 3) sonic-mgmt-common: Add YANG and REST transformer codes for CMIS DIAG <br>  |
| System Ready Enhancements <br> ***Deferred from 202111*** |Reviewed on 10/5 | |BRCM | Dell/ <br> Nvidia |9/29/2021 | | [875](https://github.com/Azure/SONiC/pull/875/files) | No | | Today there is no easy way to know when the device is ready in terms of control/dataplane. The change allows declaration of System ready (Syslog/CLI) when all the services(dockers+host) are up and ready. Also define a framework for each service to declare itself ready based on their application criteria.  |
| SONiC fanout support <br> ***Deferred from 202111*** | Stretch goal  |  |MSFT |TBD  | | | | No| |Change fanout switch o.s to SONiC |
| 100% SONiC YANG model <br> ***Deferred from 202111*** | NA |  |MSFT | MSFT/<br>YANG WG | Sep 30 | |[Yang Project](https://github.com/Azure/sonic-buildimage/projects/4) | No | |Build a full and complete YANG model for SONiC configDB |
| Deprecating Python2 platform daemons <br> ***Deferred from 202111*** | NA | |MSFT | Dell | Aug 30 | | |N/A | |All platform daemons will run using Python 3. Python 2 support will be removed. Vendors must build and install Python 3 sonic-platform packages. <br> Question: Will there be new platform APIs to be added in 202111? @Guohan to confirm |
| MACSEC enhancement: primary & fallback case <br> ***Deferred from 202111*** | N/A |  |MSFT |BRCM<br>Juniper |  N/A | | |No | |MACsec can enable primary and fallback Connectivity Association Keys(CAK) at a same time. Meanwhile the primary and fallback key can be switched or replaced without any outage. |
| SONiC management repo  Python3 compliance |  | | MSFT |  |  | |  |  | | |
| Active Active ToRs |  | | MSFT |  |  | |  |  | | Link manager, Warm reboot |
| Vxlan enhancement |  | | MSFT  |  |  | |  |  | | Dual ToR with vxlan tunnel |
| BGP config incremental update |  | |MSFT  |  |  | |  |  | |  |
| Symcrypt integration with OpenSSL |  | | MSFT |  |  | |  |  | | For FIPs 140-3 |
| Sorted next hop ECMP |  | | MSFT |  |  | |  |  | | |
| 400G DR support |  | | MSFT |  |  | |  |  | | |
| ACL UDF  |  | | MSFT |  |  | |  |  | | Support user defined fields in ACL. |
| Streaming Telemetry support for Syslog |  | | MSFT |  |  | |  |  | | |
| FRR version update from 7.5 to 8.1 |  | | MSFT |  |  | |  |  | | |
| ACMS and Restful API for Arista 7060 |  | | MSFT  |  |  | |  |  | | |
| PINS enhancement |  | | Google |  |  | |  |  | | |
| SAG <br> ***Deferred from 202111*** | Reviewed on 8/24/2021 | |Edgecore| Dell/<br>Intel<br>BRCM | Aug 30 |  | [837](https://github.com/Azure/SONiC/pull/837) | No |  | Static Anycast Gateway. To provide anycast gateway for host/VMs. Can be used independently, or with MCLAG to provide single gateway for MC-LAG member host. To provide the possibility for host VM mobility. Both IPv4 and v6 |
| L2 Dot1Q tunneling support |  | | EdgeCore |  |  | |  |  | | |
| VLAN Stacking |  | |EdgeCore  |  |  | |  |  | | This feature provides Q-in-Q and VLAN translation for service providers who carry traffic of multiple customers across their networks and are required to maintain the VLAN and Layer 2 protocol configurations of each customer without impacting the traffic of other customers. |
| Config Reload Enhancement: Introduce the Transaction Mechanism |  | | EdgeCore |  |  | |  |  | | In the current design of 'config reload', it does not mean the sonic configurations to be reloaded had been finished when the execution of 'config reload' has done. When the execution of 'config reload' is done, it is possible that some sonic services have not been fully populated and the system in terms of sonic services is not in ready state. It is just wasting time to initiate another 'config reload' transaction when the previous transaction has not been done. It is better to have a transaction protection to avoid that condition. |
| EVPN-MH Phase #1 |  | | EdgeCore |  |  | |  |  | | |
| Further extensions and uses of application extension framework |  | | MetaSwitch |  |  | |  |  | | |
| MPLS scalability enhancement in SAI and SWSS |  | | MetaSwitch |  |  | |  |  | | |
| Global setting to allow IPv6 link-local neighbours to always be programmed |  | | MetaSwitch |  |  | |  |  | | |
| Docker image on Bulleyes |  | |  |  |  | |  |  | | SONiC docker image on Bulleyes |
| Platform support for Edgecore AS4630 | Jan 18 | Feb 1 | Target | Edgecore | Feb 15 | Mar 1 |  | No | | sonic-buildimage changes needed to support AS4630 switch |
| Platform support for Edgecore AS7326 | Jan 18 | Feb 1 | Target | Edgecore | Feb 15 | Mar 1 |  | No | | sonic-buildimage changes needed to support AS7326 switch |
| Platform support for Edgecore AS7816 | Jan 18 | Feb 1 | Target | Edgecore | Feb 15 | Mar 1 |  | No | | sonic-buildimage changes needed to support AS7816 switch |
| Platform support for Edgecore AS5835 | Jan 18 | Feb 1 | Target | Edgecore | Feb 15 | Mar 1 |  | No | | sonic-buildimage changes needed to support AS5835 switch |
| PINS SAI Extensions |  | | Intel  |  |  | |  |  | | |
| PINS SAI.P4 enhancements for Layer2 support and VxLAN |  | | Intel  |  |  | |  |  | | |
| SRv6 policy steering w/ FRR protocols integration |  | | Intel/<br> Alibaba  |  |  | |  |  | | |
| SRv6 sBFD, DT46 |  | | Intel/<br> Alibaba  |  |  | |  |  | | |
| DASH – SAI PTF extension for SmartNIC |  | | Intel  |  |  | |  |  | | |
| SONiC with P4 DPDK (PNA architecture) – Basic SoftSwitch with DPDK |  | | Intel  |  |  | |  |  | | |
| Deterministic interface Link bring-up <br> [HLD](https://github.com/Azure/SONiC/blob/323b161349a0c0d6d2319d66026f38536c266990/doc/sfp-cmis/Interface-Link-bring-up-sequence.md) |  | | Cisco  |  |  | | [916](https://github.com/Azure/SONiC/pull/916) |  | | |

									
		
 										
