# Coil kickback and the flyback diode (electrical #1) — POST NOTE

Status: WAITING FOR OWNER OK. Nothing posted.
File: tm-kick.mp4 (77 s, own voice blend af_aoede 0.3 + bm_daniel 0.3 + am_puck 0.2 + bf_lily 0.2, own bed, NO library track, hidden keyword text baked in). Cover: cover.jpg.

## Verified facts (internal, do not publish)
- V = L di/dt. L = 0.1 H, I = 0.1 A falling to 0 in 10 µs: di/dt = 0.1 / 10e-6 = 10,000 A/s; V = 0.1 x 10,000 = 1,000 V. (Illustrative numbers; the on-screen scope is "not to scale".)
- The open switch gives the coil current nowhere to go, so the voltage rises until a path breaks down (spark across the contacts). General physics, standard textbook explanation.
- Flyback (freewheeling) diode across the coil, reverse-biased in normal operation; when the switch opens it conducts and the switch node is held near supply + the diode drop (about 0.7 V for a silicon diode).
- Ignition coil: a primary with few turns and a secondary with many turns; interrupting the primary current produces tens of thousands of volts at the plug (typical automotive ignition is tens of kV).
- Sources are textbook (inductor equation, flyback diode); no source name goes in the caption or video.

## Instagram
Caption:
```
⚡ Cut the current to a coil... and it can kick back with 1,000 volts. 😮
INDUCTOR KICKBACK explained: a coil resists any change in its current (V = L × di/dt). Open a switch fast and the voltage spikes, sparks across the contacts and can kill a transistor. The fix is a flyback diode: it gives the current a loop, and the spike is held to about the supply plus 0.7 V. Car ignition coils use this effect on purpose.

👇 Have you ever seen a switch spark? DOUBLE TAP if you have, comment where! 👇

🔔 Follow @tinymechanisms_30 for one mechanism explained every day
📤 Send this to a friend who likes electronics
🔖 Save this for your next circuit
.
.
.
```
Hashtags (30): `#electronics #inductor #flybackdiode #electricalengineering #physics #howitworks #engineering #diy #circuit #stem #science #learnelectronics #electrician #maker #arduino #raspberrypi #hardware #voltage #coil #ignitioncoil #relay #transistor #electrical #engineeringstudent #physicsfacts #electronicsprojects #sciencefacts #tinymechanisms #mechanisms #explained`
Pinned comment (by hand): `Which one would you guess spikes higher: a relay coil or a car ignition coil? Tell us below 👇` (no answer given)

## YouTube Short
Title: Why a Coil Kicks Back 1,000 Volts (Flyback Diode Explained)
Description: Why does cutting the current to a coil create a huge voltage spike? V = L di/dt, a worked example (0.1 H, 0.1 A, 10 µs gives 1,000 V), and the flyback diode that stops it. Subscribe for one mechanism explained every day.
Tags: inductor kickback, flyback diode, V = L di/dt, inductor voltage spike, electronics explained, relay coil, ignition coil, how coils work, electrical engineering
Hashtags (3): #Shorts #electronics #physics
