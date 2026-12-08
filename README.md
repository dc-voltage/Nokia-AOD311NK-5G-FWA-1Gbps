> [!CAUTION]
> **IMPORTANT DISCLAIMER**
> 
> This repository and its linked content are strictly for educational and research purposes. We do not support, promote, or encourage any illegal activities or Terms of Service violations. Modifying your ODU/IDU devices or firmware carries inherent risks, including voiding your warranty or permanently bricking your device. Proceed entirely at your own risk. The devices used for this research were obtained from the second-hand/scrap market and are not associated with any active official ISP subscription. We strongly discourage anyone from retaining or modifying equipment that is still under an active service agreement.

 ┌────────────────────────────────────────────────────────┐
     │                   5G CORE NETWORK                      │
     │                                                        │
     │   [ OAM / TR-069 Server ]      [ Public Internet / CDN]│
     │              │                               │         │
     │     UPF (Session-AMBR: 40M)         UPF (Plan AMBR: 1G)│
     │              │                               │         │
     │     APN: jioairfibermu                  APN: jionet    │
     └──────────────┬───────────────────────────────┬─────────┘
                    │   5G Radio Interface (Uu)     │
                    │   Dual PDU Sessions           │
     ┌──────────────▼───────────────────────────────▼─────────┐
     │               ODCPE (Nokia AOD311NK - SDX62)           │
     │                                                        │
     │   Cellular Modems (rmnet_data0)      (rmnet_data1)     │
     │                │                          │            │
     │        VLAN Tag: 1999              VLAN: 0 / 100       │
     │                └────────────┬─────────────┘            │
     │                      Ethernet Switch                   │
     └─────────────────────────────┼──────────────────────────┘
                                   │ Gigabit Ethernet (PoE)
                                   │ 802.1Q Trunk
     ┌─────────────────────────────▼──────────────────────────┐
     │               INDOOR UNIT (Wi-Fi Router)               │
     │                                                        │
     │   • VLAN 1999 Interface ──> Internal TR-069 Client     │
     │   • VLAN 0 / 100 (WAN)  ──> Wi-Fi / LAN Clients (1Gbps)│
     └────────────────────────────────────────────────────────
