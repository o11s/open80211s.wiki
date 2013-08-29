# Mesh Basic Service Set (MBSS) Channel Switching

Mesh STAs usually has to operate in the same frequency or the same channel after initiating or joining the mesh network. MBSS channel switching is protocol defined by IEEE 802.11s to mitigate the interference. The sources of interference could be either from the radar signal or from the nearby devices operating in the same frequency. MBSS channel switching can be used to reassign mesh STA channels to ensure the MBSS connectivity. 

Based on IEEE Std 802.11s-2011 section 11.9.7.2a, any mesh STAs is allowed to trigger the mesh channel switching attempt by informing all the mesh STAs in the network to switch to a new operating channel. The Mesh Channel Switch Announcement which consists of Mesh Channel Switch Parameters (MCSP) element together with Channel Switch Announcement (CSA) element, are generated in beacon, probe response and CSA action frame to inform other peer mesh STAs to switch to another new operating channel. The mesh STA that receives the Mesh CSA should forward the CSA to others as long as the TTL is not 0 and the received precedence value is greater than the current precedence value. Both fields can be found in MCSP element. 

Our MBSS channel switch implementation are based the patches of IBSS CSA support submitted by Simon Wunderlich. Revisit on our patches are required once the IBSS CSA support are upstream later.

The limitations of our MBSS channel implementation are as follow:
1. Switching between different bands, such as 2.4GHz to 5GHz, are not allowed.
2. Switching from different channel widths are not allowed. This means that HT20 channel can only switch to another HT20 channel, or HT40+ to another HT40+ channel.

CSA is triggered using the NL80211_CMD_CHANNEL_SWITCH from userspace by any mesh STAs.