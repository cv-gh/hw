# HarmonyOS + Windows OPS Integration
## Huawei IdeaHub K3 — Deep Dive for Classroom Screen Sharing

---

## 1. Why Does the IdeaHub K3 Have Two Operating Systems?

The Huawei IdeaHub K3 is not simply a display — it is a **dual-OS smart terminal**. It ships with two
independent computing environments that coexist on the same piece of hardware:

| Layer | OS | Hardware | Role |
|-------|----|----------|------|
| Built-in | **HarmonyOS** | ARM SoC (soldered, always present) | Display management, touch/stylus, whiteboard, camera, classroom collaboration |
| Pluggable | **Windows 11** | OPS W022 Z (Intel i7, insertable module) | Full desktop computing, standard Windows applications, IdeaShare Server broadcast |

**Neither layer alone is sufficient for a complete classroom screen sharing solution.**
They are designed to work in tandem — HarmonyOS provides the interaction and collaboration layer;
Windows OPS provides the compute and broadcasting engine.

---

## 2. The OPS Module — What It Is

**OPS** stands for **Open Pluggable Specification** — an Intel-defined industry standard for pluggable
PC modules that slot directly into compatible displays via a JAE 80-pin connector.

### Huawei OPS W022 Z Specifications
| Component | Spec |
|-----------|------|
| CPU | 12th Gen Intel Core i7-12700 (Alder Lake) |
| iGPU | Intel UHD Graphics 770, 1.5 GHz max |
| RAM | 16GB DDR4 (8GB × 2 dual channel) |
| Storage | 512GB SSD |
| Network | Wi-Fi 6 (802.11ax), Bluetooth 5.2, 1× RJ45 |
| Video Out | HDMI 1.4 (IO) + HDMI 2.0 (JAE 80-pin) — supports 4K@60Hz |
| Ports | 3×USB 2.0, 3×USB 3.0, MIC IN, LINE OUT |
| Pre-installed | **IdeaShare Server** (Huawei screen sharing service) |
| Connection | JAE 80-pin slot on rear of IdeaHub K3 |

The OPS W022 Z physically slides into the IdeaHub K3 and disappears into the chassis —
there are no external cables. From the user's perspective, the IdeaHub K3 becomes a
Windows PC with a giant 4K touchscreen.

---

## 3. How HarmonyOS and Windows OPS Are Physically Connected

The JAE 80-pin connector is not just a power plug — it carries multiple signal types:

```
┌─────────────────────────────────────────────────────────────────┐
│                  JAE 80-pin Connector (Internal)                │
│                                                                 │
│  OPS W022 Z (Windows)              IdeaHub K3 (HarmonyOS)      │
│  ┌──────────────┐                  ┌──────────────────────┐    │
│  │ HDMI 2.0 OUT │ ──── video ───► │ Internal HDMI IN     │    │
│  │ USB Host     │ ◄─── HID  ───── │ USB Device (touch)   │    │
│  │ Audio Out    │ ──── audio ───► │ Speakers / Amp       │    │
│  │ DC Power     │ ◄─── 12V  ───── │ PSU                  │    │
│  └──────────────┘                  └──────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

### Signal Paths Explained

| Signal | Direction | What It Does |
|--------|-----------|--------------|
| **HDMI 2.0 (4K@60Hz)** | OPS → IdeaHub display | Windows desktop video output appears on the 4K panel |
| **USB HID** | IdeaHub touch → OPS | Every finger touch and stylus stroke on the screen is forwarded to Windows as a standard HID touch/pen event |
| **Audio** | OPS → IdeaHub speakers | Windows audio plays through the IdeaHub K3's built-in speakers |
| **DC Power** | IdeaHub PSU → OPS | IdeaHub powers the OPS module — no separate power cable needed |

**Critical insight for screen sharing**: The IdeaHub K3 acts as a *display + input router*. It shows
the Windows desktop (from OPS HDMI) on its panel, and forwards every touch/stylus event back
to Windows via USB HID. From Windows' perspective, the IdeaHub K3 is just a **4K touchscreen
monitor with a digitizer** — it has no idea HarmonyOS exists underneath.

---

## 4. The HarmonyOS Overlay — How Annotations Work

When a teacher writes on the IdeaHub K3 screen with the stylus:

```
Teacher touches stylus to screen
        │
        ▼
IdeaHub K3 IR touch sensor detects stroke
        │
        ▼
HarmonyOS intercepts the touch event
        │
        ├──► [HarmonyOS Whiteboard Mode]
        │       HarmonyOS draws the stroke locally on its own canvas
        │       overlaid on top of whatever Windows is displaying
        │       (Windows does NOT receive this input)
        │
        └──► [Windows PC Mode / Annotation Mode]
                HarmonyOS forwards the touch as USB HID Pen events → OPS
                Windows receives it as a standard stylus input
                Apps like OneNote, PowerPoint, MS Whiteboard render the stroke
                IdeaShare Server then captures this as part of the Windows desktop ✓
```

### Why This Distinction Matters for Screen Sharing

| Mode | Where annotation is drawn | Captured by IdeaShare? | Visible on group screens? |
|------|--------------------------|------------------------|--------------------------|
| HarmonyOS Whiteboard (standalone) | On HarmonyOS canvas, overlaid locally | ❌ IdeaShare Server captures Windows desktop only | ❌ Not in broadcast |
| HarmonyOS Whiteboard (IdeaShare broadcast) | On HarmonyOS canvas | ✅ When HarmonyOS broadcasts its own screen | ✅ Via HarmonyOS broadcast path |
| Windows PC Mode (HID passthrough) | In Windows application (OneNote etc.) | ✅ IdeaShare Server captures full Windows desktop | ✅ Fully replicated on all screens |

**Recommended configuration for classroom screen sharing:**
Use **Windows PC Mode with HID passthrough** so that all annotations are drawn natively in
Windows and broadcast via IdeaShare Server — this gives the lowest latency and most reliable
replication across all group IdeaHub K3 screens.

---

## 5. One-Tap OS Switching — The Dual-OS User Experience

HarmonyOS manages which "layer" the teacher sees. The IdeaHub K3 supports instant switching:

```
┌─────────────────────────────────────────────────────────────────┐
│                 IdeaHub K3 Display (Teacher View)               │
│                                                                 │
│  [HarmonyOS Mode]              [Windows OPS Mode]              │
│  ┌───────────────┐             ┌───────────────────┐           │
│  │  Whiteboard   │  ◄──────►  │  Windows Desktop  │           │
│  │  Camera feed  │  one-tap   │  PowerPoint        │           │
│  │  IdeaShare    │  switch    │  Browser           │           │
│  │  control panel│            │  Any Windows app  │           │
│  └───────────────┘             └───────────────────┘           │
│                                                                 │
│  ← Swipe / button press switches between the two               │
└─────────────────────────────────────────────────────────────────┘
```

**In practice during a lesson:**
1. Teacher opens Windows mode → loads PowerPoint on OPS (full Windows slide deck)
2. Teacher taps "annotate" → IdeaHub K3 overlays HarmonyOS annotation toolbar over Windows
3. Teacher writes on slide → HID events go to Windows → drawn in PowerPoint/Whiteboard
4. Teacher presses "whiteboard" → switches to HarmonyOS full-screen blank canvas
5. Teacher presses "OPS" → instantly back to Windows PowerPoint, exactly where they left it

---

## 6. IdeaShare Server — Why It Lives on the OPS (Windows)

The **IdeaShare Server** is a **Windows background service** pre-installed on the OPS W022 Z.
It is the engine that broadcasts the teacher's screen to all group displays.

### Why it runs on Windows (OPS) and not HarmonyOS:

| Requirement | Why Windows OPS handles it |
|-------------|---------------------------|
| **Full desktop capture** | Uses Windows DXGI Desktop Duplication API — captures every pixel of the Windows framebuffer including all running applications, video, cursor |
| **Hardware video encoding** | Uses Intel Quick Sync (iGPU on i7-12700) for H.264/H.265 encoding — fast, low CPU overhead, hardware-accelerated |
| **1-to-many broadcast** | IdeaShare Server manages the multicast session, handles all receiver connections simultaneously over LAN |
| **Windows app ecosystem** | Teacher needs standard apps (PowerPoint, browsers, domain-joined resources) — only possible on Windows |
| **Network stack** | OPS has its own dedicated RJ45 and Wi-Fi 6 — stable dedicated network connection for broadcast |

### IdeaShare Server Data Flow

```
Windows Desktop (OPS i7)
        │
        ▼  DXGI Desktop Duplication API
Full frame buffer (4096×2160 @ 60fps raw)
        │
        ▼  Intel Quick Sync H.265 encoder
Compressed video stream (~5–15 Mbps)
        │
        ▼  Huawei IdeaShare Protocol (UDP multicast)
Network: 239.10.10.100:5000  ──────────────────────────────────┐
        │                                                       │
        ▼                                                       ▼
IdeaHub K3 G1 (65")                              IdeaHub K3 G4 (65")
HarmonyOS IdeaShare Receiver                     HarmonyOS IdeaShare Receiver
        │                                                       │
        ▼                                                       ▼
Full-screen render (4K)                          Full-screen render (4K)
```

**The switch handles this efficiently**: because it is UDP multicast (not unicast), the switch
sends the video stream exactly once on the network regardless of whether 2 or 6 displays are
receiving it. No bandwidth multiplication.

---

## 7. What HarmonyOS Provides That OPS Cannot

Even with a powerful Windows OPS, HarmonyOS is essential — it is not optional middleware.
Here is what only HarmonyOS provides:

### 7A. Touch & Stylus Input Management
The IdeaHub K3's IR touch overlay and PET stylus communicate **directly with HarmonyOS**,
not with Windows. HarmonyOS is the gatekeeper for all input:
- In HarmonyOS mode: strokes go to HarmonyOS whiteboard canvas
- In PC mode: HarmonyOS routes strokes to Windows via USB HID

Without HarmonyOS, the physical touchscreen would have no input driver bridge to Windows.

### 7B. Camera and AI Features
- The built-in camera module is managed by HarmonyOS
- AI auto-framing, speaker tracking, and gesture recognition are HarmonyOS services
- Video conferencing apps on Windows access the camera via a HarmonyOS virtual camera driver exposed as a standard USB UVC device

### 7C. IdeaShare Group Pull (Classroom Control)
When the teacher wants to pull a student group's screen to the main display, this is orchestrated
by **HarmonyOS's multi-screen collaboration framework**, not by Windows:
- HarmonyOS on the teacher IdeaHub K3 sends a "pull request" to a group IdeaHub K3 over LAN
- The group IdeaHub K3 HarmonyOS accepts the pull and starts streaming its screen back
- HarmonyOS on the teacher unit receives the stream and either:
  - Displays it in a window alongside Windows content (picture-in-picture)
  - Switches the display to the group screen full-screen

### 7D. Wi-Fi Direct Projection (No Network Required)
HarmonyOS supports Wi-Fi Direct peer-to-peer connections — teacher can mirror their screen
directly to one group display without any network switch, using device-to-device Wi-Fi. This is
entirely a HarmonyOS feature, invisible to Windows OPS.

### 7E. IdeaShare Key Pairing
The IdeaShare Key USB dongle (plugged into a student's laptop or mobile) pairs via HarmonyOS's
wireless projection protocol — a student can project *their* device screen to a group IdeaHub K3
using the dongle. This is managed by the HarmonyOS layer.

---

## 8. Classroom Screen Sharing — Step-by-Step with Both Layers

Here is exactly what happens during a teaching session, mapped to which layer handles each step:

```
STEP 1: Teacher powers on IdeaHub K3
  → HarmonyOS boots (always first, embedded SoC)
  → IdeaHub K3 detects OPS W022 Z in JAE slot
  → Switches display source to OPS HDMI (Windows boots on OPS)
  → Teacher sees Windows desktop on 86" 4K screen

STEP 2: Teacher opens PowerPoint (Windows, on OPS)
  → PowerPoint runs on Intel i7 (Windows OPS)
  → Video output: OPS HDMI → IdeaHub 4K panel
  → Touches: IdeaHub touch sensor → HarmonyOS → USB HID → Windows

STEP 3: Teacher starts broadcast
  → Teacher taps IdeaShare panel icon (HarmonyOS floating toolbar)
  → HarmonyOS sends "start broadcast" signal to IdeaShare Server (Windows service on OPS)
  → IdeaShare Server activates DXGI capture on Windows desktop
  → Begins encoding and multicasting to all group IdeaHub K3 (65") units

STEP 4: All group screens (IdeaHub K3 65") receive broadcast
  → HarmonyOS IdeaShare Receiver on each group unit receives UDP multicast
  → Decodes H.265 stream in hardware
  → Renders full-screen: teacher's complete Windows desktop visible on every group display

STEP 5: Teacher annotates on slide (Windows PC Mode)
  → Teacher stylus touches IdeaHub K3 screen
  → HarmonyOS routes touch as HID Pen event → OPS Windows
  → PowerPoint / Whiteboard app renders the stroke on Windows desktop
  → IdeaShare DXGI capture picks up the annotated frame
  → Encoded and broadcast → all group screens update in <200ms

STEP 6: Teacher switches to full whiteboard
  → Teacher taps "Whiteboard" button (HarmonyOS)
  → HarmonyOS switches display to its own canvas (away from OPS HDMI)
  → Teacher draws freely on HarmonyOS whiteboard
  → IdeaShare broadcasts HarmonyOS screen instead of Windows desktop
  → All group screens show the whiteboard in real-time

STEP 7: Teacher pulls a group's screen
  → Teacher taps Group G2 icon in IdeaShare panel (HarmonyOS)
  → HarmonyOS sends pull request to G2's IdeaHub K3 over LAN
  → G2 IdeaHub K3 HarmonyOS streams its screen back
  → Teacher IdeaHub K3 HarmonyOS displays G2 content on main screen
  → IdeaShare broadcasts this to all other group screens simultaneously
```

---

## 9. OPS Without HarmonyOS vs. HarmonyOS Without OPS — Comparison

### OPS Only (No HarmonyOS) — What You Would Lose
| Feature | Impact |
|---------|--------|
| Touch/stylus input | Broken — no HID bridge from display touch to Windows |
| Annotation overlay | Not possible — no HarmonyOS canvas layer |
| Group screen pull | Not available — no HarmonyOS multi-device framework |
| Wi-Fi Direct projection | Not available — HarmonyOS-only feature |
| Camera/AI | No driver bridge — Windows cannot access the camera |
| One-tap whiteboard | Not possible — requires HarmonyOS to switch sources |
| IdeaShare Key pairing | Not possible — HarmonyOS manages wireless pairing |

### HarmonyOS Only (No OPS) — What You Would Lose
| Feature | Impact |
|---------|--------|
| Windows applications | No Office, no domain-joined apps, no legacy software |
| IdeaShare Server broadcast | Not available — IdeaShare Server is a Windows service |
| H.265 hardware encoding | No Intel Quick Sync; ARM SoC encoding is limited |
| Full desktop screen sharing | HarmonyOS can share its own screen but not a full Windows session |
| Network drive access | No Windows domain/SMB network resource access |
| Peripheral compatibility | No standard Windows driver support for USB devices |

### Together — What You Gain
- **Complete Solution**: Windows handles all content; HarmonyOS handles all interaction
- **Seamless UX**: Teacher sees one device with one screen; complexity is hidden
- **Reliable Broadcast**: IdeaShare Server (Windows) + DXGI = complete framebuffer capture,
  no "black window" issues that plague app-level screen share
- **All Classroom Modes**: Teaching, Discussion, Demo, Comparison — all enabled by the
  combined HarmonyOS (control) + IdeaShare Server (broadcast) stack

---

## 10. Summary — Why OPS + HarmonyOS Integration Is the Core of This Solution

```
┌─────────────────────────────────────────────────────────────────────┐
│              WHAT EACH LAYER OWNS IN THE SOLUTION                   │
│                                                                     │
│  HarmonyOS (ARM SoC)              OPS W022 Z (Intel i7, Windows)   │
│  ┌─────────────────────┐          ┌─────────────────────────────┐  │
│  │ • Touch/pen routing │          │ • PowerPoint / Browser      │  │
│  │ • Whiteboard canvas │          │ • Full Windows desktop      │  │
│  │ • IdeaShare control │          │ • IdeaShare Server (svc)    │  │
│  │ • Group pull/push   │  ◄────►  │ • DXGI frame capture        │  │
│  │ • Camera/AI mgmt    │          │ • H.265 Quick Sync encode   │  │
│  │ • Wi-Fi Direct      │          │ • UDP multicast broadcast   │  │
│  │ • Mode switching    │          │ • Windows peripheral drivers│  │
│  └─────────────────────┘          └─────────────────────────────┘  │
│          │                                     │                    │
│          └──────────────────┬──────────────────┘                   │
│                             ▼                                       │
│              4K Display + Touch Panel + Speakers                    │
│     (teacher sees ONE seamless interactive teaching surface)        │
└─────────────────────────────────────────────────────────────────────┘
```

The integration of HarmonyOS with Windows OPS is not an add-on feature — it is the **architectural
foundation** of the solution. HarmonyOS is the intelligent interaction layer that makes the 4K
display a collaborative classroom tool; Windows OPS is the content and broadcast engine. Neither
achieves the full classroom screen sharing use case alone.

---

*Reference hardware: Huawei IdeaHub K3 (65"/75"/86") + OPS W022 Z (i7-12700)*
*Reference software: HarmonyOS (built-in) + Windows 11 (OPS) + Huawei IdeaShare Server (pre-installed on OPS)*
