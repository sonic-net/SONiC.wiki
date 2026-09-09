# Contributing Hardware to the SONiC Community Lab @ UNH

This guide helps a hardware vendor contribute one or more devices to the SONiC Community Hardware Testing Lab at the University of New Hampshire InterOperability Laboratory (UNH-IOL).

It is based on Nexthop AI's experience contributing two switches. Confirm the current requirements with the SONiC TSC and UNH-IOL before committing equipment or shipping.

## What the Lab Provides

The SONiC Community Hardware Testing Lab is hosted and maintained by UNH-IOL for the SONiC Foundation. It is intended to support automated testing, visibility into SONiC image quality, validation across diverse platforms, and community troubleshooting and development.

The lab provides common infrastructure such as management networking, test servers, VPN access, remote power infrastructure, and cooling. The vendor provides the equipment that makes up its testbed, including switches and the cables required for the test topology.

Testbeds are physically and logically isolated. Physical access is restricted to UNH-IOL staff, and remote users are granted access only to the equipment associated with their testbed.

## Contribution Model

A typical vendor contribution consists of:

* Two identical SONiC-capable switches in a back-to-back topology
* Any vendor-specific fanout, control switch, server, or adapter required by the proposed test plan
* Interconnect cables, optics, or DACs required for the topology
* Rack rails or other mounting hardware required for a standard four-post rack
* A vendor point of contact who owns the access list and technical follow-through
* A technical owner who can diagnose platform-specific failures and work with the SONiC community when fixes are needed

The testbed design should be reviewed with UNH-IOL first.

## Contribution Steps

### Step 1: Engage with UNH-IOL to Plan Testbed Space, Power, and Logistics

Contact the current UNH-IOL lab point of contact and confirm:

* Device model, form factor, rack units, weight, and number and speed of ports
* Power requirements
* Proposed topology, including whether two identical switches are required
* Required cable types and lengths. For a short back-to-back copper topology, UNH-IOL indicated a preference for short 0.5 m or 1 m DACs
* Rack rail, mounting, grounding, and power requirements
* Whether a dedicated test server, fanout, or additional network connection is needed
* Whether remote PDU control is available for the contributed sockets, or whether reboots must be requested from the lab administrator
* The current shipping address and receiving contact

### Step 2: Identify the Vendor Point of Contact and Access List

Designate one vendor point of contact before shipment. The point of contact should be able to:

* Maintain the list of people who need access
* Notify UNH-IOL when users join, leave, or no longer need access
* Keep the vendor's internal inventory and serial-number records current

Send UNH-IOL the name and email address of each person who needs access. Access is user-specific; do not share VPN credentials. The vendor should use its own secure process for distributing internal device credentials and should never place passwords in shipping paperwork, public documents, or chat channels. See the [[SONiC Community Lab Access Policy]] for details.

### Step 3: Plan for Equipment Agreements

Equipment leaving the vendor's facility may need equipment loan agreements or other paperwork. Plan for this internally and with UNH-IOL.

### Step 4: Prepare the Equipment as a Testbed

Include the product and associated accessories such as rack kits and copper cables in the shipment.

### Step 5: Ship with a Complete Handoff Package

Send the UNH-IOL point of contact a shipment notice before pickup, including all relevant details about the package (carrier, tracking number, number of boxes, contents, and serial numbers).

Use the current shipping instructions supplied by UNH-IOL. Confirm the address and receiving contact before shipping.

### Step 6: Coordinate Rack-Up and Initial Bring-Up

After delivery, confirm receipt with UNH-IOL and work with the lab staff until the product is powered on and accessible over VPN.

## References

* [SONiC Hardware Testing Lab @ UNH](https://github.com/sonic-net/SONiC/wiki/SONiC-Hardware-Testing-Lab-@-UNH)
* [SONiC Community Lab Access Policy](https://github.com/sonic-net/SONiC/wiki/SONiC-Community-Lab-Access-Policy)
* [SONiC Community Lab Acceptable Usage Policy](https://github.com/sonic-net/SONiC/wiki/SONiC-Community-Lab-Acceptable-Usage-Policy)