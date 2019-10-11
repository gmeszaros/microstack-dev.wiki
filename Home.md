after microstack.init.

$ sudo microstack.ovs-vsctl get Open_vSwitch . iface_types
[dpdk, dpdkr, dpdkvhostuser, dpdkvhostuserclient, erspan, geneve, gre, internal, "ip6erspan", "ip6gre", lisp, patch, stt, system, tap, vxlan]
$ sudo microstack.ovs-vsctl get Open_vSwitch . dpdk_initialized
true
