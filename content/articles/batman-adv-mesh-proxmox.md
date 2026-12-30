---
date: "2026-12-30T14:25:10+09:00"
title: "Simulating a mobile ad hoc network with batman-adv on Proxmox"
tags: ["Networking", "Linux", "Proxmox", "Homelab"]
---

I recently learned about the MPU5, a radio used by the US military that forms a mobile ad hoc network (MANET): every radio relays traffic for the others, and the network rearranges itself as people move, without any fixed infrastructure. The MPU5 uses proprietary routing, but the Linux kernel includes an open source protocol built on the same idea: [batman-adv](https://www.open-mesh.org/), short for "Better Approach To Mobile Ad-hoc Networking, advanced".

It doesn't need radios to be tried out. batman-adv works on anything that behaves like an Ethernet interface, including the virtual NICs of a VM. This article shows how to build a three-node mesh on Proxmox, cut one of its links and watch the traffic find another way.

## The topology

If the three VMs shared a single bridge, each would be a direct neighbour of the others and nothing would ever need relaying. Instead, each link gets its own bridge, which stands for two nodes being within radio range of each other:

| Bridge    | Link            |
| --------- | --------------- |
| `vmbr101` | mesh-a - mesh-b |
| `vmbr102` | mesh-b - mesh-c |
| `vmbr103` | mesh-a - mesh-c |

On the Proxmox host, these bridges have no physical port and no address:

```
auto vmbr101
iface vmbr101 inet manual
        bridge-ports none
        bridge-stp off
        bridge-fd 0
        mtu 1560
```

The MTU is higher than usual because batman-adv wraps each frame in its own header. Carrying normal 1500-byte packets takes about 1532 bytes on the underlying link, and 1560 leaves some margin. With a smaller MTU, batman-adv still works, but has to fragment large packets.

## The VMs

The nodes are three small Debian VMs (1 vCPU, 1 GB of RAM, 8 GB of disk), installed without a desktop. `batman-adv` ships with Debian's kernel, so only its command-line tool is missing:

```bash
apt install batctl
modprobe batman-adv
batctl -v
```

```
batctl debian-2025.0-2 [batman-adv: 2024.2]
```

I set up the first VM, then cloned it twice. Clones need their own hostname, machine ID and SSH host keys.

Each VM keeps its first NIC on the LAN for SSH, and gets two more for the mesh, with the firewall unchecked and the MTU left to "same as bridge":

| VM     | `ens19`   | `ens20`   |
| ------ | --------- | --------- |
| mesh-a | `vmbr101` | `vmbr103` |
| mesh-b | `vmbr101` | `vmbr102` |
| mesh-c | `vmbr102` | `vmbr103` |

## Starting the mesh

On each node, the two mesh NICs are handed to batman-adv, which exposes the whole mesh as a single interface, `bat0`:

```bash
modprobe batman-adv
ip link set ens19 up
ip link set ens20 up
batctl if add ens19
batctl if add ens20
ip link set bat0 up
ip addr add 10.99.0.1/24 dev bat0 # .2 on mesh-b, .3 on mesh-c
```

Only `bat0` gets an IPv4 address. There are no routes to configure and no controller: the nodes discover each other. These commands don't survive a reboot, which is convenient for a lab.

After a few seconds, mesh-a sees both of its neighbours. In the outputs below, I replaced the MAC addresses with node names:

```
root@mesh-a:~# batctl n
IF             Neighbor              last-seen
        ens19      mesh-b               0.048s
        ens20      mesh-c               0.124s
```

## Cutting a link

Next, mesh-a loses its direct link to mesh-c:

```bash
ip link set ens20 down
```

`batctl` has its own traceroute, which shows the path through the mesh:

```
root@mesh-a:~# batctl tr 10.99.0.3
traceroute to 10.99.0.3 (mesh-c), 50 hops max, 20 byte packets
 1: mesh-b   *  0.003 ms  0.336 ms
 2: mesh-c  0.504 ms  0.303 ms  0.309 ms
```

mesh-c is still reachable, now through mesh-b, and a longer ping over the new path showed no packet loss. Nothing was reconfigured: batman-adv found the other route by itself.

The regular `traceroute` wouldn't show any of this. batman-adv works at layer 2, so to IP the whole mesh looks like one large Ethernet switch, and mesh-c is always a single hop away. This is also why any application works over the mesh unchanged.

## Closer to real radios

Shutting an interface down is a clean failure, which the node knows about immediately. A radio moving out of range is different: packets just stop arriving. `tc` can imitate that by dropping outgoing packets, on both ends of the link:

```bash
tc qdisc add dev ens20 root netem loss 100%
```

A lower percentage imitates a poor link rather than a dead one. batman-adv chooses routes by link quality, so past a certain loss, two good hops should win over a bad direct link. The following restores the link:

```bash
tc qdisc del dev ens20 root
```

What VMs can't show is what makes real wireless meshes difficult: interference, range, and nodes sharing the same airtime, which costs throughput at each hop. That takes actual hardware. [OpenWrt](https://openwrt.org/) routers can run batman-adv, and [OpenMANET](https://openmanet.github.io/docs) combines it with long-range Wi-Fi HaLow radios on Raspberry Pi, which is about as close to an MPU5 as open source gets.
