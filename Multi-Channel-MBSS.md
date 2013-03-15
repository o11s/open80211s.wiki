# Implementation

# HOWTO
## Code

**linux**

To test the multi channel MBSS operation, you just need our custom linux kernel:

repo: `git@github.com:cozybit/open80211s.git`
branch: `ft-multi-if`

**iw (optional)**

A new iw is not required since the kernel will enable forwarding between matching meshiID by default, but in case disabling this feature is necessary, check out:

repo: `git@github.com:cozybit/iw.git`
branch: `ft-mbss-sharing`


Here we assume the reader is familiar with the build and installation process for the above.

## Operation

MBSS sharing across mesh interfaces is enabled by default. To disable this sharing, add the new mesh setup parameter `share {on, off}` while joining a mesh ID:

<pre><code>$ iw wlan0 mesh join meshtest share off
</code></pre>

Now wlan0 will be in an isolated mesh from other interfaces on the same system, even if they share the same meshID.

Otherwise path selection information sharing and frame forwarding will take place between interfaces sharing the meshID `meshtest`.

## Example
You will need 3 mesh nodes, where at least one of them has 2 physical radios. We'll call these node_1, node_2, and node_3.

As an example, let's simulate the following linear topology using multi-channel MBSS:

`node_1(0) <-----> [node_2(0), node_2(1)] <-----> node_3(0)`

The radio pairs (node_1(0), node_2(0)) and (node_2(1), node_3(0)) are on orthogonal channels as a means of enforcing a certain link topology.

### link setup
***node_1***
<pre><code>
$ iw wlan0 set type mp
$ iw wlan0 set channel 1
$ ip link set wlan0 up
$ iw wlan0 mesh join meshtest
$ ip addr add 10.10.10.1/24 dev wlan0
</code></pre>

***node_2***
<pre><code>
$ iw wlan0 set type mp
$ wi wlan1 set type mp
$ iw wlan0 set channel 1
$ iw wlan1 set channel 149
$ ip link set wlan0 up
$ ip link set wlan1 up
$ iw wlan0 mesh join meshtest
$ iw wlan1 mesh join meshtest
</code></pre>

***node_3***
<pre><code>
$ iw wlan0 set type mp
$ iw wlan0 set channel 149
$ ip link set wlan0 up
$ iw wlan0 mesh join meshtest
$ ip addr add 10.10.10.2/24 dev wlan0
</code></pre>

Now you can ping node_3 from node_1 through node_2!

### Throughput Comparison
<pre><code>
TEST             THROUGHPUT(Mb/s)        LOSS(%)       
test_0_single_hop_ab      50.297904         2.312000      
test_0_single_hop_cd      90.572187         5.503000      
test_1_sim_single_hop_ab      50.438602         2.114000      
test_1_sim_single_hop_cd      84.963941         11.084000      
test_2_bridge      50.387604         0.787000      
test_3_mmbss      47.781674         4.927000      
test_4_same_ch_mhop      23.414351         5.893000      
</pre></code>

# Known Issues