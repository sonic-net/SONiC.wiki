# SONiC Hardware Testing Lab @ UNH

The SONiC Community Hardware Testing Lab is hosted and maintained by the University of New Hampshire Interoperability Lab (UNH-IOL) on behalf of the Linux Foundation SONiC Project. Its core mission is to serve as a community testbed, facilitating continuous integration (CI/CD) and automated testing on a diverse array of hardware platforms provided by SONiC project members. By dedicating this infrastructure to community pipelines, the lab delivers critical transparency into the quality of SONiC images, validates feature readiness across various vendor equipment, and dramatically improves the community's ability to efficiently troubleshoot issues and accelerate development.

## Access to the Lab

Access to the lab (physical or remote), in the form of: 1) Providing switch hardware into the testbed; 2) Access to hardware in the lab for test debugging; or 3)Connection of Automated Testing Frameworks; is governed by the following policies:

* [[SONiC Community Lab Access Policy]]
* [[SONiC Community Lab Acceptable Usage Policy]]
* [[Contributing Hardware to the SONiC Community Lab @ UNH]]

To request access to the laboratory, please contact [nfv-lab@iol.unh.edu](mailto:nfv-lab@iol.unh.edu).  Please include your full name, company, and a description of the access requested and purpose. The UNH-IOL will confirm all access requests with the appropriate points of contact or SONiC TSC. Further specific configuration details will be provided at the time access is granted / approved.

The figure below describes the general access controls applied to the testbed’s logical networking.

![SONiC Lab Vendor VPN Logical Separation](https://github.com/user-attachments/assets/285fa7d7-dff4-4a9d-beae-90eebbf1ad98)

## Testbed Topology

The testbed aims to implement the physical topology as described in the [Testbed Overview documentation](https://github.com/sonic-net/sonic-mgmt/blob/master/docs/testbed/README.testbed.Overview.md). This deployment will evolve as equipment is added to the testbed, with the documentation on this page being updated as DUTs are deployed into the lab.

Currently, each DUT within the lab is assigned to a specific Automated Test Engine. This is to prevent trashing or conflicts between automated test runs.  In the figure, a mechanism may be provided to allow the automation systems to “check out / in” DUTs, to support reuse of hardware within the lab.

The following DUTs are operating within the lab:

### Dell S5232F-ON 32-port 100G Switch

* Connected Topology: Topology-1
* DUT:
  * SONiC Management Address: dell-s5232f-dut.sonic.iol.unh.edu
  * BMC Management Address: dell-s5232f-dut-bmc.sonic.iol.unh.edu
  * Service Ports:
    * Ethernet128 (10G Port 33): Not Connected
    * Ethernet129 (10G Port 34): Not Connected
* Fanout Switch:
  * Switch Type:  Dell S5232F-ON
  * SONiC Management Address: dell-s5232f-fanout.sonic.iol.unh.edu
  * BMC Management Address: dell-s5232f-fanout-bmc.sonic.iol.unh.edu
  * Service Ports:
    * Ethernet128 (10G Port 33): Connected to UNH testbed server ens1f3np3
    * Ethernet129 (10G Port 34): Not Connected
* Test Server
  * Connection: 

### Arista 7050CX3-32S-C32 32-port 100G Switch

* Connected Topology: Topology-1 
* DUT:
  * Switch Type: Arista 7050CX3-32S-C32 
  * SONiC Management Address: arista-7050cx3-dut.sonic.iol.unh.edu
  * BMC Management Address: N/A
  * Service Ports:
    * Ethernet128 (10G Port 33): Not Connected
    * Ethernet129 (10G Port 34): Not Connected
* Fanout:
  * Switch Type: Arista 7050CX3-32S-C32 
  * SONiC Management Address: arista-7050cx3-fanout.sonic.iol.unh.edu
  * BMC Management Address: N/A
  * Service Ports:
    * Ethernet128 (10G Port 33): Connected to UNH testbed server ens1f0np0
    * Ethernet129 (10G Port 34): Not Connected
* Test Server: arista-tester.sonic.iol.unh.edu
  * Connections:
    * ens1f0np0 connected to Ethernet128 on the fanout switch

### NextHop AI NH-4010 64-Port 800G Switch

* Connected Topology: Topology-1 
* DUT:
  * Switch Type: NextHop AI NH-4010
  * SONiC Management Address: nexthop-nh4010-dut.sonic.iol.unh.edu
  * BMC Management Address: N/A
  * Service Ports: Not connected
* Fanout:
  * Switch Type: NextHop AI NH-4010
  * SONiC Management Address: nexthop-nh4010-fanout.sonic.iol.unh.edu
  * BMC Management Address: N/A
  * Service Ports: 
    * Ethernet512 (10G/25G Port 65): Connected to UNH testbed server 
* Test Server: nexthop-tester.sonic.iol.unh.edu 
  * Connections:
    * ens1f0np0 connected to fanout switch port Ethernet512
