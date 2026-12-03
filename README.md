# Sunday Service — AV Setup Standard Operating Procedure (SOP)

> ⚠️ **Golden Rule:** Keep the show going. Most of the time, the audience never knows what never happened. But do keep a log of incidences and report to Danielle or the Stage Manager just to keep them in the loop as they do review our streams periodically.

**It's okay if things don't go as planned. It's NOT okay to keep quiet about it.**

 
> **Who:** A/V Team Lead
> **When:** Between 9:55 A.M. - 10:00 A.M.
> **Total estimated time:** ~25–30 min

---

## 1. Back Wall of Booth

### Resources

| # | Item | Notes |
|---|------|-------|
| 1 | TV Remote | Goes to the Large monitor on the Backwall. You must go downstairs to turn it on. |
| 2 | Microphone Charging Station | Charges all the wireless mics |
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
| 3 | Big Knob + Headphones | Secondary monitoring for Front of House audio and livestream audio |
| 4 | **PC 1** — Slides / Music / Presentations | Wired keyboard, wireless mouse |
| 5 | Crestron | Projection system control |
| 6 | **PC 2** — "Screens PC" | Livestream setup via Chrome; doubles as Confidence Monitor |
| 7 | **PC 3** — Stream PC | Records/encodes via vMix → YouTube + Facebook; uploads to SharePoint |
| 8 | Tablet 1 (iPad) | Sound Board control via M32 app (on Church Wi-Fi) |
| 9 | Light Board | Controls Lights for FOH |
| 10 | Tablet 2 (iPad) | Light Board control via ADJ Link app (on Church Wi-Fi) |

### Steps (~5–10 min)
> ⚠️ **Critical:** If you need credentials, Speak with your A/V Team Lead 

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
  - She'll give you last-minute OOS changes and hash out any other concerns.

> 💡 **Soft Task:** Greet the Reverend if you see him/her walking by. Greet everyone you pass. It lets people know you're there and available. This is a community — people like a friendly face.

---

## 4. Back Upstairs — Pre-Service Prep

### PC 1 Checklist

- [ ] Populate vMix with all media for the service.
- [ ] Resize today's Thumbnail (via Photos) to jpeg → save to Network Drive.
- [ ] Configure all presentation elements in vMix with the **"SG-1"** preconfigured setting.
- [ ] **Rehearsal:** Follow along with singers through Lyrics/Announcements slide decks. (Helps you get the rhythm right).
- [ ] Go through Talk Slides with the presenter (if they have slides).
- [ ] Note and correct any slide errors in PowerPoint → repopulate in vMix.
- [ ] Delete old slide decks that contain errors.
- [ ] Reconfigure new slides with **"SG-1"** setting.

### Post-Rehearsal (Music + Announcements)

Once rehearsal is done, play music for arriving congregants:

1. Chrome → YouTube → private playlist **"DO NOT DELETE Music for UNA"** (play anything from it).
2. Fade **Announcement Video** to the LIVE window while music plays. 

> ⚠️ **Copyright:** On **PC 3**, turn the vMix master volume all the way **down**. This music will be copyright-struck if heard through the livestream. Bring it back up when you go Live.

### PC 2 Checklist

- [ ] Configure livestreams on **YouTube** and **Facebook** via Chrome.
- [ ] *If you have lyrics that need to be on the confidence monitor, but not displayed for the audience: Simply Open PowerPoint on this PC and open the slideshow with the lyrics in them (You can transfer them through the Network Drive), and start Presentation View. On *Crestron* Go to the Inputs and tap Input 2 and then tap Monitor. The lyrics will appear on the confidence monitor which you can check with Camera 3. Click through them like you normally would. You will temporarily lose your view of teh Livestreams but they are still there and running.*

### PC 3 Checklist

- [ ] Bring House Lights up.
- [ ] Open **vMix** and **OBS**.
- [ ] Ensure OBS opens with vMix by default (required for PC 1's output to appear in vMix as PC 3's main output to YouTube/Facebook).
- [ ] Reset audio inputs in vMix → Stream Audio Monitoring to the Sound Board.
- [ ] Open **Plugins** (accessed through Master Volume settings in vMix).
- [ ] Configure camera settings: Hit the Menu button on the Camera Controls board. A menu will pop up: (I will populate this when I have time) 
      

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
| Screens PC | PC 2's name when remote-connected via Splashtop |
| Green Box | ADJ Link scene that arms the house lights (glows when active) | 

---

### 5.1 Go-Live Sequence (11:10 AM)

> ⚠️ **Pre-check:** Confirm the **PC 1 Operator** has silenced the pre-service music before starting the stream. No copyright strikes.

| Order | PC | Action |
|-------|----|--------|
| 1 | PC  3  | Press **5** on the Stream Deck → stream audience sees Announcements + first slide in Lyrics/Announcements deck. |
| 2 | PC  3  | Click **Start Streaming and Recording** in vMix. |
| 3 | PC  2  | Confirm receipt of signal on **YouTube** and **Facebook**. Hit **Go Live** for YouTube. Facebook goes live once it receives signal — double-check. |
| 4 | PC  1  | Display **Title Slide Thumbnail** on projectors. Ensure **Countdown** video is advanced to match the Title Thumbnail background, counter at **5:00**. |
| 5 | PC  1  | **Fade to Countdown Video.** |

> ⚠️ **Critical:** The band waits on the countdown to begin playing — the only clock that matters is yours (on the PC). Get their attention, but don't get too consumed with it. Ready or not, we're going LIVE @ 11:10 A.M.. If they're not paying attention, they will once they see the Countdown.

---

### 5.2 During Service — General Operations

#### Camera Control (PC 3)

- Use buttons **1–4** on the Sony joystick to switch which camera you're controlling.
- **Far-right screen** shows camera inputs:
  - **Red Square** = Live
  - **Green/Yellow Square** = Preview
- **Goal:** Keep the action on screen. Spread cameras so you're covered if something shifts.

| Camera | Default Position | Use |
|--------|-----------------|-----|
| 1 | Centered on Podium — Close-up | Close-ups (singer, speaker, prayer) Can not go Bel |
| 2 | Centered down the aisle — Mid to Wide | Wide shots, PnP framing |
| 3 | Mid-range, Stage Left (our right) | Stage Left coverage, audience sweeps |
| 4 | Mid-range, Stage Right (our left) | Band, wide stage coverage, "main" performance cam |

> 💡 **Rule of thumb:** Wide → Stage → Congregation → Close-up, based on the run-of-show.

#### Audio / Slides (PC 1)

- Advance slides in sync with speakers and singers.
- Use the **preview input** to peek ahead. If you don't know what's coming, click your duplicate input slide deck and scroll through it.
- The audience doesn't know about anything going wrong in the back of house. **Keep the illusion going.**

#### Moderation (PC 2)

- [ ] Hide/delete spam or inappropriate comments **immediately**.
- [ ] Pin important announcements (e.g., "Welcome," "Connection Info").
- [ ] Alert the team if the **stream health indicator** turns red or if viewers report audio dropouts.

---

### 5.3 Run-of-Show — First Song Through Meditation

#### Countdown → Title Slide → First Song

| Step | PC | Action |
|------|----|--------|
| 1 | PC 1 | When Countdown is almost done, **fade to Title Slide**. |
| 2 | PC 3 | Switch from **Input 5 → Camera 4** (band). They play through the Countdown. Flash their **lower-third**. Finish the song without feeling rushed. |
| 3 | PC 3 | Get a **wide shot** of the band + Danielle or Richard walking up to welcome the congregation. *Stay wide until things settle, then zoom in.* |
| 4 | PC 1 | **Cover Slide 1** should be up. (General design slide — looks nice when there's nothing else to show.) |
| 5 | PC 1 | **Prep decks for first performance:**
  - Title of the song goes up first.
  - Keep Cover Slide **overlaid** → cut Title Song Slide over. *(Nothing changes for the audience.)*
  - Find the **2nd instance** of Lyrics/Announcements → click once to send to **preview**.
  - Advance preview until the **first page of lyrics** is up.
    
| Step | PC | Action |
|------|----|--------|
| 6 | PC 1 | When the prayer is finished and the song is announced → **undo Overlay 1** (reveals song title). Band plays → **FADE to first page of lyrics**. Follow along. |
| 7 | PC 1 | When you have time, use **preview** to find what page the song ends on. |
| 8 | PC 3 | First shot: **Band with Performer**. Then mid-shot Stage Right / Stage Center. Then close-ups on whoever is giving the prayer. |
| 9 | PC 3 | Prep **Camera 4** and **1 or 2** for the singer (usually appears Stage Left near the band). |

#### Picture-in-Picture (PnP) — Lyrics on Stream

- **Stream Deck:** 4 buttons near the top, 2 per PnP instance.
  - Left button = **Preview**
  - Right button = **Live**
  - Pre-configured to show **Input 5** (vMix output). *It works — don't overthink it.*
- **Framing goal:** Lyrics appear to the **right of the singer**.
  - Try to get: clear shot, everything centered, or singer to one side (Cam 2 or 4) + close-up of singer (Cam 1).
  - Towards the end: wide shot with audience.
- **Drop PnP** when the song concludes — preferably **before** the Cover Slide.

> 💡 If the shot is good and you can see everything including lyrics, that's a win. But try very hard to make it clean.

#### Announcements (Danielle)

| Step | PC | Action |
|------|----|--------|
| 1 | PC 3 | Get a **center-stage shot** with Danielle (usually at the podium). Slightly off-center — her announcements (PnP Input 2) will go right next to her. |
| 2 | PC 1 | Overlay **Cover Slide** → advance Lyrics/Announcements to **Prayer Chaplain slide** → **FADE** over → cancel overlay when Danielle/Rev. Richard starts talking about prayer chaplains. |

#### Prayer Chaplains (Camera Moment #1)

- **PC 3:** Move **Camera 3** to Stage Left (over by the piano). Our chaplain should be sitting in a chair there.
- Get a **mid-range shot** that looks good with PnP.
- **Switch/AUTO** from Danielle → prayer chaplain → back to Danielle after a few moments.

#### Audience Sweep (Camera Moment #2)

- **Primarily Camera 3.**
- Sometimes we get it, sometimes we don't. Sometimes we elect **not** to (low attendance Sunday → don't show a half-empty sanctuary).
- When done: **AUTO back to Danielle**. Keep a camera **wide facing the stage** — either Richard or another singer will come up to sing us into **Meditation**. *(Keep your eyes on the OOS.)*

> 💡 Either Danielle or Rev. Richard will tell us when to **dim the lights** and bring them back during service. 

---

### 5.4 Guest Performance (Post-Meditation)

> The band comes straight out of meditation ready to play.

#### PC 3 — Camera Work for Performances

| Camera | Role |
|--------|------|
| 4 | **Main** — shows most pertinent people in one scene |
| 1 & 2 | Close-ups (singer **and** band) |
| 3 | Wide shot of the other side of stage (covers center + Stage Left in case Richard stands up to talk) |

- **Lower-thirds:** Have them ready for band + performers. Throw them up **before** the singer starts.
- **No PnP lyrics for "Performances."** Lyrics are strictly for **congregationals** (songs the Reverend asks the audience to sing — they tend to be easy).

#### PC 1

- Have **Cover Slide / Meditation slide** on **1st Overlay** → safely preload the Title Slide by CUTting over to LIVE (Again, Nothing changes for the audience yet).
- When the band starts playing → **Cover Slide overaly comes down** → Title for the song is revealed.
- Commence with first page of song lyrics. **FADE over to LIVE** and follow along.
- Towards the end: have **preview** on the **Title of Today's Talk**.
- At the end of lyrics: you can overlay or post up **Cover Slide** → when appropriate, reveal the **Talk Title Slide**.
  - *Sometimes Richard wants it up immediately. Sometimes he waits. It's recommended that you figure this out before service with him.*



---

### 5.5 The Reverend Speaks The Good Word

PC 3 - Camera Work for the Revs Talk: *It's a game of Whack-A-Mole* 

| Camera | Position | Goal |
|--------|----------|------|   
| 1 | Podium | Centered Close-up of the Reverand. He tends to settle hear to read his notes and stay on track for the message. |
| 2 | Podium Mid | A backed away shot to catch quick moments during the talk when he's not quite center. You can move this camera to the right or left of the podium, but keep one camera centered on podium as that's where he always returns too. | 
| 3 | Covers the rest of his range to Stage Right of the Podium | Catch him walking/talking. | 
| 4 | Covers the rest of his range to Stage Left of the Podium | Catch him walking/talking. |
| 2,3,4 | Mid to Wide | If he goes down the Stairs, these are the only cameras you can use. | 

**PC 1 - Follow along with his talk notes and Slides
** Mostly he sticks to the Script, but he's been known to insert a paragraph or two Right before the cue to show the slide. I suggest not holding the mouse during these times, but if you do click and hold FADE, NEXT, or an overlay and he takes forever to cue the slide, You can cancel a mouse click in Vmix by going to a blank space in the window and Right clicking off it. Then release the hold. **
---

### 6. End of Service / Shutdown
* The Rev says his thanks and to have a blessed week and the band plays us out. *
  
| Step | PC | Action |
|------|----|--------|
| 1 | Pc 1 | Put up Title Slide |   
| 2 | Pc 3 | Hit Input 5 |
| 3 | PC 1 | Send Countdown Video to Preview. Hit Play to advance to the Countdown. Once the count appears, FADE it over to LIVE. |   
| 4 | PC 1 | Find the "Rav for Unity" track and make sure it's in Vmix. Once the Band starts winding down, start playing this track. It will last beyond the end of the stream to ensure we have audio playing throughout the end of the countdown/announcements. |
| 5 | A/V Lead | Take the remote and head downstairs. You're turning off the confidence monitor and switching light control from upstairs to downstairs. Simply raise all faders on the light board on the wall in the Back of the Sanctuary and hit the "ON" button. The lights will flicker, but will remain on. This allows the light board to be turned off without effecting the light in the sanctuary | 
| 6 | PC 1 | When the Countdown gets close to 3 seconds, go ahead and FADE over the Title Slide. |
| 7 | PC 3 | FADE audio by dragging the Master Volume MIX down **slowly**. End Live Recording and Streaming by clicking the RED RECORD and STREAM buttons inside Vmix. Hit okay in the corresponding box that pops up confirming your choice to end. |
| 8 | PC 2 | Confirm that streaming has ended for both YouTube and Facebook. Lock the PC by hitting the Windows key + L |
| 9 | PC 1 | Pause the music that's playing. Your job has concluded. Press Windows key + L |  
| 10 | PC 3 | Open File Explorer and Navigate to Vmix Storage. Open Chrome and there should be a Bookmark titled "My Files" It's our SharePoint link. You're to Upload our Local Recordings here. Once finished hit the Windows key + L.  You don't have to stay there for the Upload |
| 11| A/V Team Lead | Ensure all Ipads are present and screen locked. All PCs are logged out. Hit the Switches behind you. You're just turning off the Soundboard, Amps (In the back office), Monitors, and Light Board. The PCs Stay on perpetually for remoting and for IT to deploy or Rollback whatever they need to during the week. Misty also works on Slides during the week. Ensure Mics are on the charger. Clean up the area of any detridas. The door auto-locks behind you. |

### THE END ###
### ...or is it??? ###

##  Troubleshooting  ##

---
### 7 Handling Issues

| Issue | Response |
|-------|----------|
| **Internet Drop (PC 3)** | Continue **Local Recording**. Do NOT stop production. Resume streaming immediately when connection is restored. |
| **Audio Failure** | PC 1 should have a **backup audio source** (e.g., direct line from the Sound Board) ready to switch to if primary playback fails. The **Audio Engineer** handles instructions from here. |
| **Stream Audio Failure**| PC 3 receives FOH audio from PC 1. Ensure that the Audio Inputs in Vmix are Reset and that the Master Slider for the corresponding outputs are lighting up with signal. Plugins should also be populating with signal. |
| **PCs are slowing down**| Restart them. |
| **Power is out for the entire church** | No Power? No Problem! We're going old school!! Record today's service with your phone and tripod. I Keep extras in the Back office. **I'm Kidding we're just off for the day!** If that does ever happen, the A/V Lead will text you. |
| **I forgot to hit Record**| Grab a copy of today's service from Youtube or Facebook and download it. Transfer it over through the Network folder to PC 3 and upload it to SharePoint. | 
| **The Monitors aren't turning on**| Check Cables and make sure the HDMI cable is plugged in snugly, ensure the PCs are powered on. If it's on, but not showing picture check the settings on the actual monitors and make sure the brightness and contrast are at a viewable configuration. |
|**I/O Error when Streaming**| Check to make sure that Persistent Stream Key is on for Youtube and Facebook on their respective pages. If you've confirmed that they are using the Same stream key, but the stream isn't live, Hit the RED Streaming button in Vmix to stop the stream. Then give it a few minutes and try again. If the same error pops up, restart the Stream PC and try to re-establish stream once you've logged in to it.|

  
## Glossary

### People & Roles
| Term | Definition |
|------|------------|
| **A/V Team Lead** | Sebastian is the person running the booth on Sundays. Owns the SOP, makes final calls, reports incidents. Gives good hugs.|
| **Audio Engineer** | Michael is the person at the Sound Board. Handles the mix, feedback, and audio troubleshooting. |
| **PC Operator 1-3** | The person at PC 1-3. |
| **Danielle** | Stage Manager / Worship Leader. Source of last-minute OOS changes. |
| **Rev. Richard** | The Reverend. Preaches the talk. |
| **Misty** | Works on slides during the week. |
| **Patsi** | Front Office Manager: If you need to know about events hosted at Unity North Atlanta, she's your person.|

### Locations
| Term | Definition |
|------|------------|
| **Back Wall of Booth** | The wall with the power panels, mic charger, and TV remote. |
| **Desk (Facing Stage)** | The main operator desk with all PCs, tablets, and the Light Board. |
| **Main Sanctuary Floor** | The worship space where the congregation sits. House light switch is here. |
| **Back Office** | Downstairs. Houses the TV (must be turned on with the remote), amps, and spare phone tripods. |
| **Stage Left / Stage Right** | From the **performer's** perspective. Stage Left = audience's right. Stage Right = audience's left. |
| **Podium** | The speaking position center-stage. |

### Hardware & Controls
| Term | Definition |
|------|------------|
| **Crestron** | The touch-panel that controls the projection system. Two taps: first wakes the screen, second confirms full system. |
| **Sound Board** | The main audio mixer (M32). Controlled via the **M32 app** on Tablet 1. |
| **Light Board** | Physical lighting console. Controls house lights via **ADJ Link** app on Tablet 2. |
| **Master Dimmer** | The main fader on the Light Board. Must be full-up for lights to respond to ADJ Link scenes. |
| **Green Box** | The ADJ Link scene that arms the house lights. Glows green when active. |
| **Stream Deck** | The hardware button controller on PC 3. Buttons 1–4 select cameras; top buttons control PnP instances. |
| **Sony Joystick** | The camera control joystick on PC 3. Buttons 1–4 select which camera you're driving. |
| **Confidence Monitor** | The screen facing the speaker (not the audience). Shows their notes or lyrics. Viewable via Camera 3. |
| **Smart Switch #1 / #2** | Panel 2 switches. #1 = Sound Board power. #2 = PC Monitors, Light Board, Camera Controller power. |
| **Audio Rack Power** | Panel 1, bottom switch. Powers the amps. Must be flipped first to allow warm-up. |

### Software & Systems
| Term | Definition |
|------|------------|
| **vMix** | The production software on PC 1 and PC 3. Handles playback, transitions, streaming, and recording. |
| **OBS** | Open Broadcaster Software. Opens alongside vMix on PC 3; required for PC 1's output to route into vMix as PC 3's main stream output. |
| **ADJ Link** | The app on Tablet 2 for controlling the Light Board and house lights. |
| **M32 App** | The app on Tablet 1 for controlling the Sound Board. Connects via Church Wi-Fi. |
| **Splashtop** | Remote access software. PC 2 is reachable as "Screens PC" through this. |
| **SharePoint** | Where local recordings are uploaded after service. Bookmark titled "My Files" on PC 3. |
| **Network Drive / Network Folder** | Shared file location for transferring slides, lyrics, and thumbnails between PCs. |

### vMix / Production Terms
| Term | Definition |
|------|------------|
| **Live (Program)** | The output the audience actually sees. |
| **Preview** | The input you're looking at *before* sending it to Live. Lets you peek ahead. |
| **Fade** | A smooth cross-dissolve transition from one input to another. |
| **Cut** | An instant, hard switch between inputs. |
| **Overlay** | A second input layered on top of the Live input. Used to hide/reveal slides without changing what the audience sees. |
| **PnP (Picture-in-Picture)** | A smaller window inside the main frame. Used for lyrics or announcements alongside a camera shot. |
| **Input 5** | The vMix input on PC 3 that carries PC 1's output. This is what the livestream audience sees. |
| **Lower-Third** | A name/title graphic that appears at the bottom of the screen. |
| **Master Volume** | vMix's overall audio fader. Must be brought up when going Live; must be down during pre-service music (copyright). |
| **Countdown** | The 5:00 countdown video. The band's only cue to start playing. |
| **Title Slide / Title Thumbnail** | The opening graphic for the service. Also used at the end. |
| **Cover Slide** | A general-purpose design slide. Used as filler whenever there's nothing else to show. |
| **SG-1** | Preconfigured vMix input setting for Unity North Atlanta slide decks. All presentation inputs must use this. |
| **Persistent Stream Key** | YouTube/Facebook setting that keeps the stream key saved so vMix doesn't lose the connection between sessions. |

### Service Segments
| Term | Definition |
|------|------------|
| **OOS (Order of Service)** | The master document for the day's service. Sent by Danielle via email. Contains lyrics, announcements, talk notes, and talk slides. |
| **Meditation** | A quiet, reflective segment in the service. Lights dim during it. |
| **Congregational** | A song the Reverend asks the audience to sing. Gets PnP lyrics. |
| **Performance** | A guest or solo song. Does NOT get PnP lyrics. |
| **Run-of-Show** | The sequence of segments and cues for the service. Derived from the OOS. |
| **"Rav for Unity"** | The outro track that plays during the end-of-service countdown. |
| **"DO NOT DELETE Music for UNA"** | Private YouTube playlist for pre-service background music. |

### Camera Positions
| # | Position | Typical Use |
|---|----------|-------------|
| 1 | Podium, close-up | Speaker/singer tight shots. |
| 2 | Down the aisle, mid-to-wide | Wide stage, PnP framing, podium mid-shot. |
| 3 | Stage Left (audience right), mid-range | Stage Left coverage, audience sweeps, prayer chaplains. |
| 4 | Stage Right (audience left), mid-range | Band, main performance cam, wide stage. |
| 5 | vMix output (PC 3) | Confirms vMix playback is on the livestream. |   
