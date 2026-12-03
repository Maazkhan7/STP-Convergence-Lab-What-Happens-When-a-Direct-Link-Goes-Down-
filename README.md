<div align="center">

# ⏱️ STP Convergence Lab — What Happens When a Direct Link Goes Down?

### Cisco Packet Tracer · Switching Series · Link Failure, Failover and Failback with 802.1D STP

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Protocol](https://img.shields.io/badge/Protocol-STP%20(802.1D)-orange?style=for-the-badge)
![Layer](https://img.shields.io/badge/OSI-Layer%202%20Switching-blueviolet?style=for-the-badge)
![Failover](https://img.shields.io/badge/Failover-~30%20sec-red?style=for-the-badge)
![Failback](https://img.shields.io/badge/Failback-~30%20sec-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Lab-Completed%20%E2%9C%85-brightgreen?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA%20%2F%20CCNP%20SWITCH-darkred?style=for-the-badge)

**STP gives you a loop-free network with a backup path, but the backup is not instant.**
This lab shuts down the active root-port link, watches the blocked port take over, brings the link back, and records every port state change.

</div>

---

## 📑 Table of Contents

1. [Lab Objective](#-lab-objective)
2. [Topology](#-topology)
3. [Test Procedure](#-test-procedure)
4. [Verification Stage by Stage](#-verification-stage-by-stage)
5. [STP Port State Timeline](#-stp-port-state-timeline)
6. [Why the Delay Happens](#-why-the-delay-happens)
7. [The Big Problem with Classic STP](#-the-big-problem-with-classic-stp)
8. [Commands Reference](#-commands-reference)
9. [Key Takeaways](#-key-takeaways)
10. [Next Labs](#-next-labs)
11. [Author](#-author)

---

## 🎯 Lab Objective

Starting from the 3-switch triangle built in the previous STP lab, test what happens during a **direct link failure**:

| # | Question | Evidence |
|---|----------|----------|
| 1 | Which port is the root port and which is blocked before the failure? | `show spanning-tree` on SW-A |
| 2 | What does STP do when the root-port link goes down? | Port roles and states right after the failure |
| 3 | How long does the standby port take to forward? | Listening → Forwarding (about 30 sec) |
| 4 | What happens when the original link returns? | Failback, with another transition period |

---

## 🗺️ Topology

```text
                         ┌──────────────┐
                         │     PC0      │
                         │ 192.168.1.2  │
                         └──────┬───────┘
                                │ Fa0/24
                         ┌──────┴───────┐
                         │    SW-A      │  ← all tests run here
                         └──┬────────┬──┘
                       Fa0/2│        │Fa0/1  ← link we bring DOWN
              (🟠 Alternate)│        │(🟢 Root port)
                            │        │
                       Fa0/2│        │Fa0/1
                    ┌───────┴──┐  ┌──┴───────┐
 PC1 ──── Fa0/24 ───┤  SW-B    │  │   SW-C   ├─── PC2
 192.168.1.1        │          ├──┤  (root)  │    192.168.1.3
                    └──────────┘  └──────────┘
                          Fa0/3 ──── Fa0/3
```

> 📸 `![Topology](images/01-direct-link-down-topology.png)`

| Item | Value |
|------|-------|
| STP mode | IEEE 802.1D (`Spanning tree enabled protocol ieee`) |
| VLAN | VLAN 1 |
| SW-A Bridge ID | Priority `32769` (32768 + sys-id-ext 1), MAC `00E0.F777.9232` |
| Root Bridge ID | Priority `32769`, MAC `0090.2B88.C4B7` |
| Timers | Hello 2 s · Max Age 20 s · Forward Delay 15 s |
| Link cost | 19 per FastEthernet link |

> ℹ️ The root bridge is reached through SW-A Fa0/1 at a cost of 19 (one hop), so the root is **SW-C**, the neighbor on that link. Run `show spanning-tree` on SW-C to confirm.

---

## 🧪 Test Procedure

| Step | Action | Device |
|:----:|--------|--------|
| 1 | Record the baseline STP state | SW-A |
| 2 | Bring **Fa0/1** down (the root-port link) | SW-A / link |
| 3 | Check STP immediately after the failure | SW-A |
| 4 | Check STP again after about 30 seconds | SW-A |
| 5 | Bring **Fa0/1** back up | SW-A / link |
| 6 | Check STP immediately after recovery | SW-A |
| 7 | Check STP again after about 30 seconds | SW-A |

---

## 🔍 Verification Stage by Stage

### ✅ Stage 1 — Baseline (Before the Failure)

```text
SW-A# show spanning-tree
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0090.2B88.C4B7
             Cost        19
             Port        1 (FastEthernet0/1)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     00E0.F777.9232
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------
Fa0/2            Altn BLK 19        128.2    P2p      <-- 🟥 blocked (alternate) port
Fa0/1            Root FWD 19        128.1    P2p      <-- 🟨 root port, forwarding
Fa0/24           Desg FWD 19        128.24   P2p
```

| Port | Role | State | Meaning |
|------|------|-------|---------|
| **Fa0/1** | Root | FWD | Best path to the root (cost 19), carries all traffic |
| **Fa0/2** | Alternate | BLK | Backup path, kept silent to prevent a loop |
| **Fa0/24** | Designated | FWD | Access port toward PC0 |

> 💬 **Annotation in the lab:** red box = blocked port, yellow box = root port. *"Now I want this Fa0/1 link to go down."*

> 📸 `![Stage 1](images/02-baseline.png)`

---

### ✅ Stage 2 — Link Goes Down (Fa0/1 Failure)

```text
%LINK-3-UPDOWN: Interface FastEthernet0/1, changed state to down
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1, changed state to down

SW-A# show spanning-tree
VLAN0001
  Root ID    Priority    32769
             Address     0090.2B88.C4B7
             Cost        38                          <-- ⬆️ cost doubled (was 19)
             Port        2 (FastEthernet0/2)         <-- 🔄 root port moved to Fa0/2

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------
Fa0/2            Root LIS 19        128.2    P2p      <-- 🟡 promoted, but only LISTENING
Fa0/24           Desg FWD 19        128.24   P2p
```

**🔎 Analysis**

| Observation | Explanation |
|-------------|-------------|
| Fa0/1 disappears from the table | The link is down, so the port is no longer part of the topology |
| Fa0/2 becomes **Root** | The alternate port is promoted immediately |
| Fa0/2 state is **LIS** (Listening) | It is **not forwarding user traffic yet** |
| Root path cost **19 → 38** | The new path is two hops: SW-A → SW-B (19) + SW-B → SW-C (19) |

> 💬 **Annotation in the lab:** *"Now this link is in listening state and takes 30 sec."* (Simulation time `00:05:34`)

> 📸 `![Stage 2](images/03-link-down-listening.png)`

---

### ✅ Stage 3 — Failover Complete (About 30 Seconds Later)

```text
SW-A# show spanning-tree
  Root ID    Priority    32769
             Address     0090.2B88.C4B7
             Cost        38
             Port        2 (FastEthernet0/2)

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------
Fa0/2            Root FWD 19        128.2    P2p      <-- ✅ now FORWARDING
Fa0/24           Desg FWD 19        128.24   P2p
```

✅ Fa0/2 moved **Listening → Learning → Forwarding** and now carries traffic over the long path SW-A → SW-B → SW-C.

> 💬 **Annotation in the lab:** *"Now this port is root after 30 sec."*

> 📸 `![Stage 3](images/04-failover-complete.png)`

---

### ✅ Stage 4 — Link Restored (Fa0/1 Comes Back Up)

```text
%LINK-5-CHANGED: Interface FastEthernet0/1, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1, changed state to up

SW-A# show spanning-tree
  Root ID    Priority    32769
             Address     0090.2B88.C4B7
             Cost        19                          <-- ⬇️ back to the short path
             Port        1 (FastEthernet0/1)         <-- 🔄 root port is Fa0/1 again

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------
Fa0/2            Altn BLK 19        128.2    P2p      <-- 🔴 back to blocking
Fa0/1            Root LIS 19        128.1    P2p      <-- 🟡 LISTENING again
Fa0/24           Desg FWD 19        128.24   P2p
```

**🔎 Analysis**

- STP prefers the **cost 19** path, so Fa0/1 is chosen as the root port again.
- Fa0/2 immediately returns to **Alternate / Blocking**.
- Fa0/1 starts at **Listening**, so the topology must converge **a second time**.

> 💬 **Annotation in the lab:** *"Now I want Fa0/1 link again to be up, and again this link takes 30 sec."*
> The topology screenshot also shows orange (non-forwarding) indicators on both ends of the restored link while it converges.

> 📸 `![Stage 4](images/05-link-restored-listening.png)`

---

### ✅ Stage 5 — Failback Complete

```text
SW-A# show spanning-tree
  Root ID    Priority    32769
             Address     0090.2B88.C4B7
             Cost        19
             Port        1 (FastEthernet0/1)

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------
Fa0/2            Altn BLK 19        128.2    P2p
Fa0/1            Root FWD 19        128.1    P2p      <-- ✅ FORWARDING again
Fa0/24           Desg FWD 19        128.24   P2p
```

✅ The network is back to its original state: **Fa0/1 = Root/FWD**, **Fa0/2 = Alternate/BLK**.

> 💬 **Annotation in the lab:** *"This is the big problem of STP: it takes time to come up, and during this time the network is down."*

> 📸 `![Stage 5](images/06-failback-complete.png)`

---

## 📊 STP Port State Timeline

```text
 EVENT 1: Fa0/1 FAILS                          EVENT 2: Fa0/1 RESTORED
 ─────────────────────────                     ───────────────────────────
 Fa0/1 : FWD ─────▶ DOWN                       Fa0/1 : DOWN ─▶ LIS ─▶ LRN ─▶ FWD
 Fa0/2 : BLK ─▶ LIS ─▶ LRN ─▶ FWD              Fa0/2 : FWD ─▶ BLK (immediately)
              15s    15s                                     15s    15s
         └──── ≈ 30 sec ────┘                         └──── ≈ 30 sec ────┘
```

| Event | Port that must converge | Path | Time before forwarding |
|-------|-------------------------|------|------------------------|
| Fa0/1 fails | **Fa0/2** (Blocking → Forwarding) | SW-A → SW-B → SW-C (cost 38) | ≈ **30 sec** |
| Fa0/1 restored | **Fa0/1** (Down → Forwarding) | SW-A → SW-C (cost 19) | ≈ **30 sec** |
| **Total across both events** | | | ≈ **60 sec** |

---

## 🧠 Why the Delay Happens

Classic 802.1D STP never lets a port jump straight to forwarding. That would risk a temporary loop while the topology is still being recalculated.

| State | Duration | What happens |
|-------|:--------:|--------------|
| Blocking | up to Max Age (20 s) when the failure is **indirect** | Listens to BPDUs only |
| **Listening** | **15 s** (Forward Delay) | Sends/receives BPDUs, no MAC learning, no forwarding |
| **Learning** | **15 s** (Forward Delay) | Builds the CAM table, still no forwarding |
| **Forwarding** | n/a | Normal traffic |

- In this lab the failure was **direct** (the link itself went down), so the switch detected it immediately. The delay seen is **Listening 15 s + Learning 15 s ≈ 30 s**.
- For an **indirect** failure (a neighbor stops sending BPDUs but the link stays up), the switch also waits for **Max Age (20 s)**, giving up to about **50 s**.

---

## 🚨 The Big Problem with Classic STP

During each convergence window, the new path is not forwarding user traffic yet:

| Impact | Why it matters |
|--------|----------------|
| ❌ Users lose connectivity for about 30 seconds per event | Voice, video and live sessions drop |
| ❌ Failback causes a **second** interruption | Restoring a good link is not free |
| ❌ TCP sessions can time out | Applications may need to reconnect |
| ❌ Not acceptable for critical networks | Banks, hospitals, NOC-managed services |

> 💡 *Tip for extra proof:* run a continuous ping (`ping -t 192.168.1.1` from PC0) while taking the link down. The timed-out requests show the outage directly.

### 🛠️ How Real Networks Fix This

| Solution | Effect |
|----------|--------|
| **Rapid PVST+ (802.1w)** | Converges in about 1 to 2 seconds instead of 30 to 50 |
| **PortFast** | Access ports skip Listening/Learning (end devices only) |
| **UplinkFast / BackboneFast** | Cisco accelerators for classic STP |
| **EtherChannel** | Bundles links so one failure does not trigger STP at all |
| **Planned root bridge** | `spanning-tree vlan 1 priority 4096` for a predictable topology |

---

## 🛠️ Commands Reference

```bash
! ---- Observe STP ----
show spanning-tree
show spanning-tree vlan 1
show spanning-tree summary
show spanning-tree interface fastEthernet 0/1

! ---- Simulate the failure ----
configure terminal
 interface fastEthernet 0/1
  shutdown                 ! link down
  no shutdown              ! link up
 end

! ---- Continuous ping from a PC ----
ping -t 192.168.1.1
```

---

## 🎓 Key Takeaways

1. 🔁 STP **does** provide automatic backup: the Alternate port took over by itself, with no manual change.
2. ⏳ A promoted port still needs **Listening (15 s) + Learning (15 s) ≈ 30 s** before it forwards.
3. 📈 The root path cost changed from **19 to 38**, showing the longer two-hop backup path.
4. 🔄 **Failback also costs time.** Restoring the good link triggers a second convergence of about 30 s.
5. 📉 Failover (≈30 s) + failback (≈30 s) ≈ **60 s of convergence time** across the test, so classic STP is slow for production.
6. 🚀 Modern networks use **Rapid PVST+** to cut convergence to a couple of seconds.
7. 🔍 `show spanning-tree` is the first command to run when users report a Layer 2 outage.

---

## 🚀 Next Labs

- [ ] Repeat the test with a continuous ping and record the lost packets
- [ ] Hard-set the **root bridge** with priority
- [ ] Enable **Rapid-PVST+** and compare convergence time
- [ ] **PortFast** and **BPDU Guard** on access ports
- [ ] **EtherChannel** between switches

---

## 👨‍💻 Author

<div align="center">

**Maaz Khan**
CCNA-Certified Network and NOC Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-maazkhanms-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maazkhanms)
[![GitHub](https://img.shields.io/badge/GitHub-maazkhanms-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/maazkhanms)

⭐ If this lab helped you, give the repo a star!

`#CCNA` `#CCNP` `#STP` `#SpanningTree` `#Convergence` `#Switching` `#CiscoPacketTracer` `#Networking`

</div>
