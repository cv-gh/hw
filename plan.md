# Classroom Screen Sharing Solution — Implementation Plan

## Problem Statement

Build a **complete display screen sharing solution** for an educational classroom where:
- A teacher can present, draw/annotate on their screen
- Everything (full display, not just app window) is replicated in real-time on 4–6+ student/group displays
- Leverages **Huawei HarmonyOS + Windows OPS** ecosystem exclusively
- All hardware and software is **pure Huawei** (no third-party display vendors)

---

## Hardware Ecosystem (from provided documents)

### Teacher Station — Huawei IdeaHub K3 (86")
| Spec | Value |
|------|-------|
| OS | HarmonyOS + Windows (via OPS) |
| Display | 86", 4K (3840×2160), 60Hz |
| RAM / Storage | 12GB RAM, 128GB Flash |
| Network | Wi-Fi 6, Bluetooth |
| OPS Slot | Optional i5/i7 module |
| Connectivity | Type-B, Type-C, USB 3.0 |
| Screen Share Key | IdeaShare Key (Type-C / Type-A) |
| Whiteboard | Ultra-low latency, annotation, QR save |
| Special Feature | Wi-Fi Direct projection (no network), sync to small screens |

### Windows OPS Module — Huawei OPS W022 Z (i7)
| Spec | Value |
|------|-------|
| CPU | 12th Gen Intel Core i7-12700 |
| RAM / Storage | 16GB DDR4, 512GB SSD |
| Display Out | HDMI 2.0 (4K @ 60Hz via JAE 80-pin to IdeaHub) |
| Network | Wi-Fi 6, Bluetooth 5.2, RJ45 |
| Pre-installed | **IdeaShare Server** (screen sharing service) |
| Ports | 3×USB 2.0, 3×USB 3.0, MIC IN, LINE OUT |

### Student / Group Displays — Huawei IdeaHub K3 (65", ×4–6 units)
| Spec | Value |
|------|-------|
| OS | HarmonyOS (native) + Windows (via optional OPS) |
| Display | 65", 4K (3840×2160), 60Hz, 10-bit color |
| RAM / Storage | 12GB RAM, 128GB Flash |
| Network | Wi-Fi 6, Bluetooth |
| Touch | Ultra-low latency stylus, 20-point touch |
| Connectivity | Type-B, Type-C, USB 3.0 |
| Screen Mirroring | IdeaShare receiver (native HarmonyOS) |
| Special Feature | Wi-Fi Direct projection, HID control from small screen |

### Huawei IdeaShare (Screen Sharing Platform)
- **Pre-installed IdeaShare Server** on OPS W022 Z — broadcasts full Windows desktop over LAN
- **IdeaShare Receiver** built into all IdeaHub K3 units (HarmonyOS native)
- **IdeaShare Key** (USB dongle, Type-C/A) for quick wireless projection pairing
- **Teacher Broadcast**: full Windows desktop + HarmonyOS overlay → all group IdeaHub K3 screens
- **Multi-screen Collaboration**: HarmonyOS-native, no login required, works on LAN
- **Wi-Fi Direct**: point-to-point mirroring fallback (no network/switch needed)
- **"View IdeaHub on small screen"**: teacher screen synced to all group displays
- **Group screen pull**: teacher can pull any group's IdeaHub screen to main display
- Works over wired LAN + Wi-Fi 6/7

### Reference Classroom Layout (from features.jpeg)
```
Setup: 1× 86" IdeaHub K3 (Teacher) + 4–6× 65" IdeaHub K3 (Group Screens)
       + 1× Managed Gigabit Switch + 1× Huawei Wi-Fi 7 Access Point

Modes (all driven by Huawei IdeaShare + HarmonyOS):
  ┌─────────────────────────────────────────────────────────────┐
  │ Teaching Mode     │ Teacher broadcasts to ALL group screens │
  │ Comparison Mode   │ Pull content from groups for comparison │
  │ Discussion Mode   │ Students use group IdeaHub whiteboards  │
  │ Demonstration Mode│ Teacher pulls group → broadcast all     │
  └─────────────────────────────────────────────────────────────┘
```

---

## Architecture Design

### Screen Sharing Stack

```
┌──────────────────────────────────────────────────────────────────┐
│                    TEACHER STATION                               │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  IdeaHub K3 (86") — HarmonyOS Layer                        │  │
│  │   • Whiteboard / Annotation overlaid on top of OPS output  │  │
│  │   • Touch input captured in HarmonyOS for draw events      │  │
│  │   • IdeaShare Key for wireless direct projection            │  │
│  └────────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  OPS W022 Z — Windows Layer                                │  │
│  │   • Full Windows desktop (4K @ 60Hz via JAE 80-pin HDMI)   │  │
│  │   • IdeaShare Server (pre-installed) — LAN screen sharing  │  │
│  │   • Huawei IdeaShare Teacher Control (HarmonyOS app)       │  │
│  │   • DXGI Desktop Duplication for full screen capture       │  │
│  └────────────────────────────────────────────────────────────┘  │
└──────────────────────┬───────────────────────────────────────────┘
                       │ Gigabit LAN + Wi-Fi 6/7
        ┌──────────────┼────────────────────────────┐
        │              │                            │
┌───────▼──────┐ ┌─────▼────────┐ ┌─────────────────▼───┐
│ IdeaHub K3   │ │ IdeaHub K3   │ │ IdeaHub K3 ×2–4     │
│ G1 (65")     │ │ G2 (65")     │ │ G3/G4/... (65")     │
│ HarmonyOS    │ │ HarmonyOS    │ │ HarmonyOS            │
│ IdeaShare    │ │ IdeaShare    │ │ IdeaShare            │
│ Receiver     │ │ Receiver     │ │ Receiver             │
└──────────────┘ └──────────────┘ └─────────────────────┘
```

### Screen Sharing Protocol Chain

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Capture | Windows DXGI Desktop Duplication API | Capture full OPS desktop at 4K@30-60fps |
| Encoding | H.264/H.265 hardware encode (Intel Quick Sync) | Low-latency video encoding |
| Transport | Huawei IdeaShare Protocol (LAN UDP multicast) | 1-to-many broadcast over Gigabit LAN |
| Decode / Render | HarmonyOS IdeaShare Receiver (native on IdeaHub K3) | Receive and render on each group IdeaHub |
| Overlay (Draw) | HarmonyOS Whiteboard → HID passthrough to Windows | Teacher annotations become part of the video stream |
| Control | Huawei IdeaShare Teacher Panel (HarmonyOS app on teacher IdeaHub) | Mode switching, who shares to whom |

---

## Implementation Phases

### Phase 1 — Hardware Procurement & Physical Setup

**Devices Required:**
- 1× Huawei IdeaHub K3 (86") — Teacher main display
- 1× Huawei OPS W022 Z (i7) — slots into IdeaHub K3 OPS bay
- 4–6× Huawei IdeaHub K3 (65") — Group/student displays
- 1× Managed Gigabit Network Switch (≥8 ports, IGMP snooping for multicast)
- 1× Huawei Wi-Fi 7 Access Point (AX7 series) — for wireless projection fallback
- Structured Cat6/Cat6A cabling — star topology, all screens wired to switch
- IdeaShare Key (Type-C/A, ×1 per teacher station) — for wireless direct pairing
- VESA wall mounts or mobile trolley stands

**Physical Installation:**
- Mount teacher IdeaHub K3 (86") at front of classroom (facing students)
- Install OPS W022 Z into IdeaHub K3 OPS bay (JAE 80-pin slot)
- Mount 4–6 IdeaHub K3 (65") around classroom walls or at group station areas
- Run Cat6A Ethernet from each IdeaHub K3 RJ45 port to switch
- Connect teacher IdeaHub K3 LAN to same switch
- Mount Wi-Fi 7 AP centrally on ceiling

### Phase 2 — Network Configuration

**Switch Configuration:**
```
- Enable IGMP Snooping (for multicast screen share broadcast)
- Create dedicated VLAN for classroom devices (e.g., VLAN 10: 192.168.10.0/24)
- QoS: prioritize UDP multicast traffic (DSCP EF / 46)
- Set MTU = 9000 (Jumbo frames) for high-throughput video streams
- Port security: MAC whitelist per port
```

**IP Assignment (static / DHCP reservation):**
```
192.168.10.1   — Network Switch management
192.168.10.2   — Wi-Fi 7 AP management  
192.168.10.10  — Teacher IdeaHub K3 (HarmonyOS)
192.168.10.11  — Teacher OPS W022 Z (Windows)
192.168.10.20  — IdeaHub K3 G1 (65")
192.168.10.21  — IdeaHub K3 G2 (65")
192.168.10.22  — IdeaHub K3 G3 (65")
192.168.10.23  — IdeaHub K3 G4 (65")
192.168.10.24  — IdeaHub K3 G5 (65", if applicable)
```

**Multicast Group:** `239.10.10.100` — used for screen broadcast stream

### Phase 3 — Software Stack Installation

#### 3A. Teacher OPS (Windows — OPS W022 Z)

1. **IdeaShare Server** — Pre-installed on OPS; verify service is running
   - Huawei's proprietary LAN screen sharing service
   - Broadcasts full Windows desktop to all IdeaHub K3 receivers on the network
   - Pairs with IdeaShare Key (USB dongle) for wireless direct projection

2. **Huawei IdeaShare Teacher Control Panel** (HarmonyOS app on teacher IdeaHub K3)
   - Accessible from HarmonyOS layer on teacher IdeaHub K3 (one-tap from main UI)
   - Discovers all group IdeaHub K3 units on LAN automatically
   - Enables 1-click broadcast, group screen pull, comparison modes
   - No login required, works offline on local network

3. **Screen Capture Component** (for complete desktop mirror):
   - **Primary**: Huawei IdeaShare Server uses Windows DXGI Desktop Duplication API — captures the full Windows desktop frame buffer at 4K@30-60fps. This is the native path, no additional software needed.
   - **Fallback**: If IdeaShare has limitations, deploy **OBS Studio** with Virtual Camera + NDI plugin on OPS; IdeaHub K3 HarmonyOS NDI receiver app to consume the stream.

4. **Whiteboard Annotation Integration:**
   - Teacher uses IdeaHub K3 touch screen for annotation
   - HarmonyOS whiteboard layer overlaid on IdeaHub display
   - Since the IdeaHub K3 receives OPS output via internal HDMI and overlays HarmonyOS UI on top, the combined output (Windows + HarmonyOS annotation) is what's visible on the physical screen
   - **Recommended approach**: IdeaHub K3 in PC Mode — HarmonyOS sends touch/pen input as HID events to Windows OPS → teacher annotates natively in Windows (Microsoft Whiteboard / OneNote) → IdeaShare Server captures full Windows desktop including annotations

#### 3B. Student / Group Displays (HarmonyOS — IdeaHub K3 65")

1. **IdeaShare Receiver** — Built natively into HarmonyOS on each IdeaHub K3
   - Automatically discovers and connects to IdeaShare Server on teacher OPS
   - Renders full-screen broadcast from teacher station
   - No app installation needed — native HarmonyOS feature

2. **HarmonyOS Whiteboard** — Local whiteboard for Discussion Mode
   - Each group IdeaHub K3 has native whiteboard access
   - Content can be shared back to teacher via IdeaShare "group pull" feature

3. **Device naming / group assignment** — Label each IdeaHub K3 in IdeaShare as G1–G4
   - Done via HarmonyOS Settings → Device Name on each unit

#### 3C. HarmonyOS Configuration (IdeaHub K3)

1. **IdeaShare broadcast mode** — enable from HarmonyOS Settings → Multi-screen Collaboration
2. **OPS Switching** — set default source to OPS HDMI (Windows); HarmonyOS whiteboard accessible via one-tap
3. **Mirror/Projection settings** — enable "View IdeaHub's content on small screen" broadcast via Wi-Fi

### Phase 4 — Screen Sharing Configuration (Core)

#### Primary Path: Huawei IdeaShare Server Broadcast (Full Desktop)

```
Teacher presses "Broadcast" in IdeaShare Teacher Panel (HarmonyOS)
        ↓
IdeaShare Server on OPS W022 Z captures full Windows desktop
  via DXGI Desktop Duplication API (captures entire display framebuffer)
  + HarmonyOS annotation overlay (composited at IdeaHub K3 hardware level)
        ↓
Encoded: H.264/H.265 via Intel Quick Sync (iGPU on i7-12700)
  Target: 1920×1080 @ 30fps (recommended for 4-6 receivers without frame drops)
  Alt: 3840×2160 @ 30fps H.265 for 4K fidelity (verify switch bandwidth)
        ↓
UDP multicast to group: 239.10.10.100:5000
  All IdeaHub K3 group units subscribed to this multicast group via IGMP
        ↓
Each IdeaHub K3 (65"): IdeaShare native receiver decodes H.264/H.265
  → HarmonyOS renders full-screen
  Latency target: <200ms end-to-end
```

#### Annotation Replication
- Teacher writes/draws on IdeaHub K3 touch screen
- HarmonyOS whiteboard captures strokes → composites over OPS desktop output
- The physical display on IdeaHub K3 shows composite (Windows + annotations)
- IdeaShare Server captures the Windows desktop; to capture annotations:
  - **Method 1 (Recommended)**: IdeaHub K3 PC Mode — HarmonyOS sends touch/pen as HID events to Windows OPS → annotations drawn in Microsoft Whiteboard / OneNote on Windows → captured in IdeaShare desktop broadcast ✅
  - **Method 2**: Use HarmonyOS's built-in IdeaShare multicast — broadcasts the full HarmonyOS screen (composited Windows + whiteboard overlay) to all IdeaHub K3 group units natively
  - **Method 3 (Fallback)**: Connect IdeaHub K3 HDMI-OUT to a capture card on OPS W022 Z → Windows sees composite feed as input → IdeaShare captures that combined output

### Phase 5 — Classroom Modes Implementation

| Mode | Trigger | Behavior | Implementation |
|------|---------|----------|----------------|
| **Teaching Mode** | Teacher taps "Broadcast All" in IdeaShare panel | Teacher's full screen → all group IdeaHub K3 displays | IdeaShare Server multicast to all registered IdeaHub K3 units |
| **Discussion Mode** | Teacher taps "Stop Broadcast" | Each group works on their own IdeaHub K3 whiteboard | IdeaShare clears broadcast; each IdeaHub K3 uses HarmonyOS native whiteboard |
| **Demonstration Mode** | Teacher selects group G2 "Demo" | G2 screen → teacher display + all other IdeaHub K3 screens | IdeaShare pulls G2 IdeaHub K3 stream as new broadcast source |
| **Comparison Mode** | Teacher selects G1+G2+G3 | Split view on teacher display and all screens | IdeaShare quad-view layout broadcast from teacher IdeaHub K3 panel |

### Phase 6 — Testing & Validation

**Test Matrix:**

| Test | Expected | Pass Criteria |
|------|----------|---------------|
| Full desktop share (1 teacher → 4 IdeaHub K3) | All 4 screens mirror teacher screen | <200ms latency, no artifacts |
| Full desktop share (1 teacher → 6 IdeaHub K3) | All 6 screens mirror teacher screen | No dropped frames >5% |
| Annotation replication | Teacher draws → appears on all group screens | Stroke appears within 300ms |
| Mode switch: Teaching→Discussion→Demo | Screens update accordingly | Mode change <2s |
| Network resilience | Unplug/replug one IdeaHub K3 LAN | Auto-reconnects to broadcast stream |
| 4K resolution test | 4K content on teacher screen | Group screens render at ≥1080p |
| Whiteboard + slide simultaneous | Annotation over PowerPoint | Both visible on all screens |

---

## Key Technical Decisions

### 1. Screen Capture Method
**Decision: Huawei IdeaShare Server native DXGI capture on Windows OPS**
- Purpose-built for this hardware ecosystem, zero third-party dependencies
- Captures full Windows desktop framebuffer including all applications
- Fallback: OBS NDI if IdeaShare has broadcast limitations

### 2. Transport Protocol
**Decision: UDP Multicast over wired LAN**
- One stream serves all receivers (efficient, scalable to 6+ displays)
- Requires IGMP snooping on switch (configured in Phase 2)
- Wired preferred; Wi-Fi 7 as fallback for wireless-only installs

### 3. Annotation Capture
**Decision: HarmonyOS pen/touch input as Windows HID events (Method 1)**
- Teacher annotates on IdeaHub K3 touchscreen
- HarmonyOS sends touch data to Windows OPS as HID input
- Windows application (OneNote / MS Whiteboard) captures strokes
- IdeaShare Server captures Windows desktop → all annotations visible in broadcast
- **Avoids need for HDMI capture card** (simpler, fewer components)

### 4. Resolution / Frame Rate Trade-off
| Config | Bandwidth per stream | Bandwidth × 6 receivers | Recommended for |
|--------|---------------------|--------------------------|-----------------|
| 1080p @ 30fps H.264 | ~3–5 Mbps | ~18–30 Mbps | Reliable 6+ screens |
| 1080p @ 60fps H.264 | ~6–8 Mbps | ~36–48 Mbps | Smooth animation |
| 4K @ 30fps H.265 | ~10–15 Mbps | ~60–90 Mbps | 4K fidelity (verify switch) |
- Gigabit switch easily handles all above configs
- Start with 1080p @ 30fps, upgrade to 4K if testing passes

---

## Bill of Materials Summary

| Item | Model | Qty | Role |
|------|-------|-----|------|
| Interactive Display (Teacher) | Huawei IdeaHub K3 86" | 1 | Teacher main screen |
| OPS Module (Teacher) | Huawei OPS W022 Z (i7) | 1 | Windows compute on teacher IdeaHub |
| Interactive Display (Groups) | Huawei IdeaHub K3 65" | 4–6 | Group student screens |
| Screen Sharing Software | Huawei IdeaShare (pre-installed on OPS) | — | Full desktop broadcast, built-in |
| IdeaShare Key | Huawei IdeaShare Key (Type-C/A) | 1 | Wireless direct pairing dongle |
| Network Switch | Managed Gigabit (≥8p, IGMP) | 1 | LAN backbone |
| Wi-Fi Access Point | Huawei Wi-Fi 7 AP | 1 | Wireless fallback |
| Cabling | Cat6A, patch panels | — | Wired connectivity |
| Mounting | VESA brackets / trolleys | per display | Physical installation |

---

## Risk & Mitigation

| Risk | Mitigation |
|------|-----------|
| Annotation not captured in broadcast | Use HarmonyOS HID passthrough (Method 1); fallback: HDMI capture card on OPS |
| High latency on Wi-Fi | Enforce wired Ethernet for all displays; Wi-Fi only as emergency fallback |
| IdeaShare broadcast not covering all classroom modes | Supplement with OBS NDI on OPS + HarmonyOS NDI receiver |
| 6+ screens causing bandwidth saturation | Use multicast (not unicast); switch handles 1 stream, not 6 copies |
| IdeaHub K3 HarmonyOS + Windows mode switching confusion | Configure IdeaShare to auto-switch to OPS input on class start |
| Group IdeaHub K3 not connecting to teacher IdeaShare | Static IP + manual IdeaShare device registration fallback |

---

## Implementation Todos

1. Hardware procurement and physical installation
2. Network switch VLAN/QoS/IGMP configuration
3. IP address assignment and connectivity testing
4. Huawei OPS W022 Z Windows setup + IdeaShare Server verification
5. Huawei IdeaShare Teacher Panel setup on teacher IdeaHub K3 (HarmonyOS)
6. IdeaShare Receiver configuration on all group IdeaHub K3 (65") units
7. HarmonyOS IdeaHub K3 multi-screen collaboration settings
8. Screen sharing broadcast configuration and first test (1→4 displays)
9. Annotation passthrough testing (HarmonyOS HID → Windows)
10. All classroom modes testing (Teaching, Discussion, Demo, Comparison)
11. 4K/resolution optimization based on test results
12. Network resilience and failover testing
13. Teacher user training and operational guide creation
14. Final acceptance testing (all 4–6 displays simultaneously)
