## Table of Contents

1. [[Specification|Mesh-HT-Mixed-Mode-Operation---Implementation-Notes#wiki-spec]]
2. [[Files|Mesh-HT-Mixed-Mode-Operation---Implementation-Notes#wiki-files]]
3. [[HT Protection|Mesh-HT-Mixed-Mode-Operation---Implementation-Notes#wiki-protection]]
3. [[Basic Rates|Mesh-HT-Mixed-Mode-Operation---Implementation-Notes#wiki-basic]]

## Where is it specified <a name="spec"></a>

Protection rules for HT mesh STA in a MBSS is specified in section 9.23.3.5 of IEEE 80211s standard.  For our implementation, we've used **IEEE Draft P802.11-REVmbTM/D12, November 2011**.

## Where is it implemented <a name="files"></a>

Changes have be made to ```nl80211```, ```cfg80211``` and ```mac80211```. ```net/mac80211/mesh_plink.c``` should be your starting point if you intend to review and/or extend this code.

## Protection mode <a name="protection"></a>

Currently, we support only two protection modes 
1. non-HT mixed mode - this is selected when we see any of our established stations doesn't support HT
2. no-protection mode - this is the default protection mode when a mesh starts. This is selected when all our established stations are HT supported.

Protection mode has to be determined at two check points,
* When a new peer joins the mesh
* When a peer leaves the mesh

 ## Basic rates <a name="basic"></a>

Section 13.2.3 of IEEE 80211s standard requires BSSBasicRateSet of mesh nodes to be identical to establish peer link. Mesh uses mandatory rates as default basic rates and advertises them in Information Elements