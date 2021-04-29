## Welcome to YANG Subgroup

Subgroup goal is to support YANG models for SONIC and act as governing body for new YANG models as they are added in SONiC. 
> [SONiC YANG Guideline document](https://github.com/Azure/SONiC/blob/master/doc/mgmt/SONiC_YANG_Model_Guidelines.md)

**SONiC Community**
* Any change to Config_db schema **MUST** include YANG model schema change
* PR covering YANG model update **MUST** be reviewed and approved by YANG subgroup


**YANG Model PRs**
<br>If you have a change in config_db or have created PR for YANG model changes, please follow following steps:
> 1. Create PR covering YANG model changes 
> 2. Please send notification to sonic-yang-subgroup@googlegroups.com alias.
> 3. Label "Yang" will be added to your PR and will be scheduled for review in YANG subgroup. 
> 4. Please join YANG subgroup meeting (Thursday 10:00-11:00am pst) for presenting your PR. 
> 5. Please view the status of YANG PRs on [YANG Project Tracker](https://github.com/Azure/sonic-buildimage/projects/4)

**Subgroup Recordings**
>[Meeting Recordings](https://www.opencompute.org/wiki/Networking/SONiC) 

### SONiC YANG Models :
|SN#|	Sonic Table |	Yang Model exists| 
|---------|--------|-------------|
|1|	[DEVICE_METADATA:localhost](https://github.com/Azure/sonic-buildimage/blob/master/src/sonic-yang-models/yang-models/sonic-device_metadata.yang)|Y |
|2|	MAP_PFC_PRIORITY_TO_QUEUE |N|
|3|	QUEUE	|[PR 7281](https://github.com/Azure/sonic-buildimage/pull/7281)	|
|4|	WRED_PROFILE	|[PR 7281](https://github.com/Azure/sonic-buildimage/pull/7281)|	
|5|	SCHEDULER	|[PR 7281](https://github.com/Azure/sonic-buildimage/pull/7281)|	
|6|	[PORTCHANNEL](https://github.com/Azure/sonic-buildimage/blob/master/src/sonic-yang-models/yang-models/sonic-portchannel.yang)	|Y|
|7|	[FLEX_COUNTER_TABLE](https://github.com/Azure/sonic-buildimage/blob/master/src/sonic-yang-models/yang-models/sonic-flex_counter.yang)	|Y|
|8|	[PORT](https://github.com/Azure/sonic-buildimage/blob/master/src/sonic-yang-models/yang-models/sonic-port.yang) 	|Y|	
|9|	[CRM](https://github.com/Azure/sonic-buildimage/blob/master/src/sonic-yang-models/yang-models/sonic-crm.yang)	|Y|	
|10|	BUFFER_PG	|N|	
|11|	[BGP_NEIGHBOR](https://github.com/Azure/sonic-buildimage/blob/cfd09bf06df6e495ab594bba6211d75daa680b72/src/sonic-yang-models/yang-models/sonic-bgp-neighbor.yang) 	|N|	
|12|	[INTERFACE](https://github.com/Azure/sonic-buildimage/blob/master/src/sonic-yang-models/yang-models/sonic-interface.yang)	|Y|	
|13|	PFC_WD	|N||
|14|	PORT_QOS_MAP	|N|	
|15|	MGMT_INTERFACE	|N|	
|16|	BUFFER_QUEUE	|N|	
|17|	TC_TO_PRIORITY_GROUP_MAP	|N|
|18|	[DEVICE_NEIGHBOR_METADATA](https://github.com/Azure/sonic-buildimage/blob/master/src/sonic-yang-models/yang-models/sonic-device_neighbor.yang)	|Y|	
|19|	TELEMETRY	|N|	
|20|	FEATURE_TABLE	|N|	
|21|	DSCP_TO_TC_MAP	|[PR 7375](https://github.com/Azure/sonic-buildimage/pull/7375)|	
|22|	[LOOPBACK_INTERFACE](https://github.com/Azure/sonic-buildimage/blob/master/src/sonic-yang-models/yang-models/sonic-loopback-interface.yang)	|Y|	
|23|	RESTAPI	|N|	
|24|	[VERSION](https://github.com/Azure/sonic-buildimage/blob/master/src/sonic-yang-models/yang-models/sonic-versions.yang)	|Y|	
|25|	[ACL](https://github.com/Azure/sonic-buildimage/blob/master/src/sonic-yang-models/yang-models/sonic-acl.yang)	|Y|	
|26|	CABLE_LENGTH	|N|	
|27|	BUFFER_PROFILE	|N|	
|28|	[VLAN](https://github.com/Azure/sonic-buildimage/blob/master/src/sonic-yang-models/yang-models/sonic-vlan.yang)	|Y|	
|29|	AAA/TACACS |N|	
|30|	[BGP](https://github.com/Azure/sonic-buildimage/blob/cfd09bf06df6e495ab594bba6211d75daa680b72/src/sonic-yang-models/yang-models/sonic-bgp-global.yang)|Y|
|31|	DHCP Relay |N|		
|32|	MUX	|N|		
|33|	SYSLOG	|N|		
|34|	LLDP	|[PR 7191](https://github.com/Azure/sonic-buildimage/pull/7191)|		
|35|	NAT	|[PR 7051](https://github.com/Azure/sonic-buildimage/pull/7051)|		
|36|	[Breakout_config](https://github.com/Azure/sonic-buildimage/blob/be3d4e9a81f9306c4d320723a4cbc4674e1dc050/src/sonic-yang-models/yang-models/sonic-breakout_cfg.yang)	|Y|	
|37|	Sonic extension |N|		
|38|	[COPP](https://github.com/Azure/sonic-buildimage/blob/5c0980cfb3ca2d817fb7d660fa443bb545388391/src/sonic-yang-models/yang-models/sonic-copp.yang)	|[PR 7199](https://github.com/Azure/sonic-buildimage/pull/7199)|	
