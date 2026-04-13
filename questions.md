# Supplier Meeting Questions
## Collaborative Classroom with Huawei IdeaHub
**Use Case:** 2× 86" IdeaHub (Teacher) + 4× 65" IdeaHub (Group Screens) + 1× Wi-Fi 7 AP + Network Switch
**Modes:** Teaching | Comparison | Discussion | Demonstration

---

## 🖥️ Hardware & Setup

1. Can the **65" group IdeaHub K3 units** receive IdeaShare broadcast without their own OPS module, or does each unit need one?
2. What is the **minimum network switch spec** (managed/unmanaged, PoE, IGMP snooping) required for UDP multicast to work reliably across 1×86" + 4×65"?
3. Does the **Wi-Fi 7 AP** replace the network switch, or are both required? What is the fallback if the AP fails?
4. Can the **OPS W022 Z** be upgraded to i9 or more RAM for heavier workloads?

---

## 📡 IdeaShare & Classroom Modes

5. **Teaching Mode** — What is the broadcast latency from OPS to group screens under normal LAN load?
6. **Comparison Mode** — When the teacher pulls content from G1–G4 simultaneously, does the 86" screen split into 4 quadrants automatically? What is the maximum number of simultaneous pulls?
7. **Discussion Mode** — Can students project their own laptop to the group 65" screen via IdeaShare Key? Is the dongle included in the package?
8. **Demonstration Mode** — When a group broadcasts to all screens, does the teacher's 86" also receive the feed, or does it remain the control console?

---

## 💻 OPS & HarmonyOS Integration

9. Is **IdeaShare Server** pre-licensed on the OPS W022 Z, or is there a separate per-device / per-year software license?
10. When switching from HarmonyOS Whiteboard back to Windows OPS mid-lesson — are annotations **preserved or lost**?
11. Does the HarmonyOS **Group Pull** feature work if group screens are non-Huawei displays (e.g., third-party display with OPS)?
12. In Windows PC Mode, does **HID passthrough** (touch/stylus) work with all Windows applications, or only Huawei-certified apps?

---

## 🔌 Competing OPS Modules

13. Which **third-party OPS vendors** (e.g., Logitech, Barco, NEC) are compatible with IdeaHub K3's JAE 80-pin slot?
14. If using a **non-Huawei OPS**, does IdeaShare Server still function, or is it locked to Huawei OPS hardware?
15. What is the **TCO difference** between Huawei OPS W022 Z vs. a comparable third-party i7 OPS module?

---

## 🏫 Deployment & Support

16. For a **multi-room rollout** (e.g., 10 classrooms), is there a centralised management console (MDM) for IdeaShare Server and HarmonyOS devices?
17. Does the OPS Windows module support **domain join** (Active Directory / Azure AD / Entra ID)?
18. What is the **warranty and on-site SLA** for the IdeaHub K3 and OPS W022 Z separately?
19. Is there a **training program** for IT admins and teachers included, or is it a separate engagement?
20. What is the **roadmap** for HarmonyOS updates — are they pushed OTA, and can they be deferred in a school environment?
