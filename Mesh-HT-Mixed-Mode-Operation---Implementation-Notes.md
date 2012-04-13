## Table of Contents

1. [[Specification|Mesh-HT-Mixed-Mode-Operation---Implementation-Notes#wiki-spec]]
2. [[Files|Mesh-HT-Mixed-Mode-Operation---Implementation-Notes#wiki-files]]
3. [[HT Protection|Mesh-HT-Mixed-Mode-Operation---Implementation-Notes#wiki-protection]]
4. [[Basic Rates|Mesh-HT-Mixed-Mode-Operation---Implementation-Notes#wiki-basic]]
5. [[Peering|Mesh-HT-Mixed-Mode-Operation---Implementation-Notes#wiki-peering]]
5. [[Testing|Mesh-HT-Mixed-Mode-Operation---Implementation-Notes#wiki-testing]]

## Where is it specified <a name="spec"></a>

Protection rules for HT mesh STA in a MBSS is specified in section 9.23.3.5 of IEEE 80211s standard.  For our implementation, we've used **IEEE Draft P802.11-REVmbTM/D12, November 2011**.

## Where is it implemented <a name="files"></a>

Changes have be made to ```nl80211```, ```cfg80211``` and ```mac80211```. ```net/mac80211/mesh_plink.c``` should be your starting point if you intend to review and/or extend this code.

## Protection mode <a name="protection"></a>

Protection mode selection takes place inside ```mesh_set_ht_prot_mode()```. The function iterates through all station entries in its ```sta_list``` and sets a flag ```non_ht_sta``` on seeing any non-HT station that has ESTAB any link with us. Currently, we support only two protection modes 

1. non-HT mixed mode - this is selected when we see any of our established stations doesn't support HT
2. no-protection mode - this is the default protection mode when a mesh starts. This is selected when all our established stations are HT supported.

Protection mode has to be determined at two check points,

* When a new peer joins the mesh.
* When a peer leaves the mesh.

Only way to determine the current protection mode in operation is via dmesg.

```
$ dmesg | grep -e protection -e nonHT
[  857.303489] mesh_plink 42:00:00:00:00:00: nonHT sta (42:00:00:00:04:00) is present
[  857.303496] mesh_plink 42:00:00:00:00:00: protection mode changed to 3
[  857.303796] mesh_plink 42:00:00:00:01:00: nonHT sta (42:00:00:00:04:00) is present
[  857.303804] mesh_plink 42:00:00:00:01:00: protection mode changed to 3
--->[  874.007964] mesh_plink 42:00:00:00:00:00: protection mode changed to 0 <--- nonHT station leaves mesh
[  874.012593] mesh_plink 42:00:00:00:01:00: protection mode changed to 0

XXX: output from zotacs?
```

Note: This function doesn't determine protection mode, if the station itself doesn't support HT. The function silently returns to the caller.
 
## Basic Rates <a name="basic"></a>

Section 13.2.3 of IEEE 80211s standard requires BSSBasicRateSet of mesh nodes to be identical to establish peer link. Mesh uses mandatory rates as default basic rates and advertises them in their Rate Information Elements. 

XXX: show a wireshark capture with basic rates advertised?

## Peering <a name="peering"></a>

 Basic rates are checked during peering. BSSBasicRateSet has to match between mesh nodes to establish peer link. Now with non-HT mixed mode protection enabled, peering is allowed between HT and non-HT. However, between two HT stations, peering is disallowed if there is channel type mismatch as HT-mixed mode protection is not yet implemented.

## Testing <a name="testing"></a>

 To be able to test BSSBasicRateSet mismatch, you would need the patch "Allow user to configure basic rates when joining" from the branch <a href=https://github.com/cozybit/open80211s/tree/ft-ht-prot-complete>ft-ht-prot-complete</a>. This will allow basic rates to be configured when joining a mesh. 

To join a mesh named bazooka with basic rates 2, 5.5 and 11 Mbps, you can use the following syntax:

```
iw mesh0 mesh join bazooka basic-rates 2,5.5,11
```

 To measure the performance with HT protection implemented for mesh, you could perform the following simple test.

###Goal:

Better throughput fairness for non-HT stations over that of non-protected HT transmissions. 

###Setup:

Three mesh nodes, namely A,B and C are required. Configure mesh nodes such that A and B are HT enabled while C operates as a non-HT station. Now join the three mesh nodes to form a mesh network. 

XXX: setup diagram comes here

###Description:

Measure the throughput rate between HT and non-HT stations when there is traffic flowing between HT stations. Compare the throughput measured with a same experiment repeated without HT protection.

###Results:

We observed fairness is achieved between HT and non-HT stations. 

XXX: Attach a plot comparing throughput with and without HT-protection