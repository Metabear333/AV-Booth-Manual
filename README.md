# Sunday Service — AV Setup SOP

> **Who:** PC Operator
> **When:** ~90 min before service
> **Total estimated time:** ~25–30 min

---

## 1. Back Wall of Booth

### Resources

| # | Item | Notes |
|---|------|-------|
| 1 | TV Remote | |
| 2 | Microphone Charging Station | |
| 3 | Wall Power Outlet | |
| 4a | **Panel 1** — Light Switch (top) / Audio Rack Power (bottom) | Back wall, right side. Switches closest to the back office door. |
| 4b | **Panel 2** — Smart Power Switches #1 & #2 | Other halves connected to power strips under the desk. **#1** = Sound Board. **#2** = PC Monitors, Light Board, Camera Controller. |

### Steps (~2 min)

1. Flip **Audio Rack Power** (Panel 1, bottom) to **ON**.
   - *Allows amps to warm up to operating temp.*
2. Press **Smart Switch #1**, then **Smart Switch #2** (Panel 2).
   - **Confirm:** Mic Receivers light up, PC Monitors light up.

> ⚠️ **Troubleshooting:** If receivers or monitors don't light up, press the switch again — they can be finicky.
> **Emergency:** Unplug the smart plug from its housing and plug directly into the outlet under the booth.

---

## 2. Desk (Facing Stage)

### Layout (Left → Right)

| # | Item | Role |
|---|------|------|
| 1 | Mic Receivers | Signal strength / audio info from live mics |
| 2 | Sound Board | Main audio control (covered later in this guide) |
| 3 | Big Knob + Headphones | Secondary monitoring for livestream audio |
| 4 | **PC 1** — Slides / Music / Presentations | Wired keyboard, wireless mouse |
| 5 | Crestron | Projection system control |
| 6 | **PC 2** — "Screens PC" | Livestream setup via Chrome; doubles as Confidence Monitor (remote via Splashtop) |
| 7 | **PC 3** — Stream PC | Records/encodes via vMix → YouTube + Facebook; uploads to SharePoint |
| 8 | Tablet 1 (iPad) | Sound Board control via M32 app (on Church Wi-Fi) |
| 9 | Light Board | |
| 10 | Tablet 2 (iPad) | Light Board control via ADJ Link app |

### Steps (~5–10 min)

1. Tap **Crestron** once → screen turns on.
2. Tap **Crestron** a second time → confirms full projection system.
   - *System takes a few minutes to come fully online.*
3. Log in to **PC 1, PC 2, and PC 3**.
4. **Tablet 2 (Light Board):**
   - Tap to wake, log in.
   - Open **ADJ Link** app (bottom of screen).
   - Go to **Scenes** → turn **Green Box** ON.
     - *You'll see it start glowing. Lights will want to come on but won't yet.*
   - On the **physical Light Board**, turn **Master Dimmer** all the way up.
     - *Lights should now come up.*
5. **PC 1 — Get the OOS:**
   - Open Chrome → Outlook (first blue icon, or type `Out` and it auto-completes to Unity North Atlanta work email).
   - Find the email from **Danielle Agramonte** with today's date.
   - It contains:

     | # | File | Format |
     |---|------|--------|
     | 1 | OOS | Word |
     | 2 | Lyrics/Announcements | PowerPoint |
     | 3 | Announcements | PowerPoint |
     | 4 | Talk Notes | Word |
     | 5 | Talk Slides | PowerPoint |

   - **Print OOS × 3** (Audio Engineer + both PC operators).
   - **Print Talk Notes × 1** (PC Operator 1 — has their slide cues).

> 💡 *OOS = Order of Service. The master document for the day's service.*

---

## 3. Main Sanctuary Floor

### Steps (~10 min)

Grab a copy of the OOS and take the TV remote downstairs.

1. **Turn the TV on.**
   - Ensure it's on **HDMI Input 1**. It should mirror whatever is LIVE on vMix (PC 1 output).
2. **Switch the house lights from ON → OFF** (main sanctuary floor switch).
   - *If done in the correct order, you'll notice a flicker but everything stays lit and operational.*
   - **Result:** You now have full control of house lights through the Light Board.

### While on the floor

- **Talk to Danielle** (Stage Manager / Worship Leader).
  - She'll give you last-minute OOS changes and any other concerns.

> 💡 **Soft Task:** Greet the Reverend if you see him/her walking by. Greet everyone you pass. It lets people know you're there and available. This is a community — people like a friendly face.

---

## 4. Back Upstairs — Pre-Service Prep

### PC 1 Checklist

- [ ] Populate vMix with all media for the service.
- [ ] Resize today's Thumbnail (via Photos) → save to Network Drive.
- [ ] Configure all presentation elements in vMix with the **"SG-1"** preconfigured setting.
- [ ] **Rehearsal:** Follow along with singers through Lyrics/Announcements slide decks.
- [ ] Go through Talk Slides with the presenter (if they have slides).
- [ ] Note and correct any slide errors in PowerPoint → repopulate in vMix.
- [ ] Delete old slides that contain errors.
- [ ] Reconfigure new slides with **"SG-1"** setting.

### Post-Rehearsal (Music + Announcements)

Once rehearsal is done, play music for arriving congregants:

1. Chrome → YouTube → private playlist **"DO NOT DELETE Music for UNA"** (play anything from it).
2. Begin **Announcement Video** while music plays.

> ⚠️ **Copyright:** On **PC 3**, turn the vMix master volume all the way **down**. This music will be copyright-struck if heard through the livestream. Bring it back up when you go Live.

### PC 2 Checklist

- [ ] Configure livestreams on **YouTube** and **Facebook** via Chrome.

### PC 3 Checklist

- [ ] Open **vMix** and **OBS**.
- [ ] Ensure OBS opens with vMix by default (required for PC 1's output to appear in vMix as PC 3's main output to YouTube/Facebook).
- [ ] Reset audio inputs in vMix → Stream Audio Monitoring to the Sound Board.
- [ ] Open **Plugins** (accessed through Master Volume settings in vMix).
- [ ] Configure camera settings:

| Camera | Position |
|--------|----------|
| 1 | Podium |
| 2 | Wide shot on Podium |
| 3 | Wide on Audience, facing Stage Left |
| 4 | On the Band, facing Stage Right |
| 5 | vMix input (PC 3) — after rehearsal, hit **"5"** to confirm vMix playback is on the livestream |

> ⚠️ Remember to bring the **Master Volume** back up in vMix when you go Live.

---

## 5. Going Live — 11:10 AM

| Order | PC | Action |
|-------|----|--------|
| 1 | PC 1 | Fade music out. |
| 2 | PC 1 | Fade Title Thumbnail over to Live. |
| 3 | PC 1 | Click the **Countdown** video → fast-forward so it matches the thumbnail, countdown starting at **5:00**. |
| 4 | PC 3 | **Go Live** + Start Recording. |
| 5 | PC 2 | **Go Live** on YouTube and Facebook. |
| 6 | PC 1 | When the stream is live, **FADE** over the Countdown → tells the band to begin playing. |

---

## Glossary

| Term | Definition |
|------|------------|
| OOS | Order of Service — master document for the day |
| SG-1 | Preconfigured vMix setting for Unity North Atlanta slides |
| Screens PC | PC 2's name when remote-connected via Splashtop (doubles as Confidence Monitor) |
| Green Box | ADJ Link scene that arms the house lights (glows when active) |   
