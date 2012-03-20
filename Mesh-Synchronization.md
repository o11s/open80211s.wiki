## Where is it specified
## Where is it implemented
## How is it implemented
### Framework

The 802.11s specification defines an extensible mesh synchronization framework.  To achieve this extensibility, the framework has been implemented using the common _operations table_ pattern frequently used in the kernel.

The table is an array of ```struct ieee80211_mesh_sync_ops``` which provides definitions for the following functions (_operations_):
```
struct ieee80211_mesh_sync_ops {
        void (*rx_bcn_presp)(...);
        void (*adjust_tbtt)(...);
        void (*add_vendor_ie)(...);
};
```
The functions will be called by the ```open80211s``` protocol at different times as required to track timing offset and correct drift.

#### rx_bcn_presp()

### Offset tracking


## Credits