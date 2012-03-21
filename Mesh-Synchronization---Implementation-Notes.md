1. [[Specification|Mesh-Synchronization---Implementation-Notes#wiki-spec]]
2. [[Files|Mesh-Synchronization---Implementation-Notes#wiki-files]]
3. [[Framework|Mesh-Synchronization---Implementation-Notes#wiki-frmwk]]
4. [[Offset Tracking|Mesh-Synchronization---Implementation-Notes#wiki-track]]

## Where is it specified <a name="spec"></a>

Mesh Synchronization is specified in the _IEEE 802.11_ Standard.  For our implementation, we've used **IEEE Draft P802.11-REVmbTM/D12, November 2011**.

## Where is it implemented <a name=files></a>

There have been changes required to ```nl80211```, ```cfg80211``` and ```mac80211```.  But the bulk of the mesh synchronization takes place in ```net/mac80211/mesh_sync.c```.  This should be your starting point if you intend to review and/or extend this code.

## <a name=frmwk><a/>Framework

The 802.11s specification defines an extensible mesh synchronization framework.  To achieve this extensibility, the framework has been implemented using the common _operations table_ pattern frequently used in the kernel.

The table is an array of ```struct ieee80211_mesh_sync_ops``` which provides definitions for the following functions (_operations_):
```c
struct ieee80211_mesh_sync_ops {
        void (*rx_bcn_presp)(...);
        void (*adjust_tbtt)(...);
        void (*add_vendor_ie)(...);
};
```
The functions will be called by the ```open80211s``` protocol at different times as required to track timing offset and correct drift.

* rx_bcn_presp() - this is called every time a mesh beacon is received.  
* adjust_tbtt() - this is called immediately before a beacon is about to be transmitted.
* add_vendor_ie() - this is called every time a beacon or a peer link management frame is about to be transmitted.

## <a name="track"></a> Offset tracking

Per-peer offset tracking takes place inside ```mesh_sync_offset_rx_bcn_presp()```.  The function is passed an ```struct ieee80211_rx_status``` that contains a filed (```rx_status->mactime```) with the local tsf value recorded at the reception of the first symbol of the beacon.  If the beacon comes from a known station (either an established peer or a peer candidate), the ```t_offset``` for that station (```sta```) is recorded in ```sta->t_offset``.  

## <a name="track"></a> Jitter Mitigation

The 802.11 specification does not describe any jitter mitigation mechanism, but some jitter compensation is essential for the correct adjustment of clock drifts.  Consider the following scenario:  
1. two stations have absolutely no drift relative to each other.
2. due to a small jitter in tsf measurements in the kernel, \[ T_{ClockDrift} \] can take any value of {-1, 0, 1}.


To compensate for jitter, subsequent offset measurements are averaged using the following formula:

\[ avg\_t\_offset_{n+1} = {T_{offset} + 7 * avg\_t\_offset_{n} \over 8} \]

When you review the code you will surely be tempted to re-order some statements to optimize the offset calculations:  think twice before doing so.  In particular, you have to consider that any access to the ```sta``` pointer must take place within the ```rcu_read_lock/unlock``` section, and also one cannot call any functions that might sleep within that section.  That includes the evident ```spin_lock()``` calls but also the calls to the driver to get or set the TSF counter (```drv_get/set_tsf()```).

Once the ```t_offset``` for a particular peer is known, the flag ```WLAN_STA_TOFFSET_KNOWN``` is set on the station so that the can be reported to userspace (e.g. ```iw```).

### 

## Credits