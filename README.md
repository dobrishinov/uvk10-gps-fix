# Quansheng UV-K10 Pro: weak GPS and how to fix it

> **Update, 26 December 2026**
>
> - **A better route for the GPS cable:** beside the display instead of under it, with the speaker and microphone wires moved away from the GPS connector. If you want to repair your radio, follow [The fix](#the-fix).
> - **Correction: GLONASS works.** I wrote before that there was no point in using it. With the new cable route the module receives it, and the satellites match my phone. See [GLONASS](#glonass-works-after-the-new-cable-route).

- [Part 1: the problem and the fix](#part-1-the-problem-and-the-fix)
- [Part 2: what the GPS module can really receive](#part-2-what-the-gps-module-can-really-receive), with the commands and the test app
- Test app for F4HWN Fusion v8: [GNSSTest-0.5.zip](GNSSTest-0.5.zip)

Discussion in the F4HWN firmware repo:
- [Weak GPS, pinched cable](https://github.com/armel/uv-k10pro-firmware-custom/issues/17)
- [GPS module, SBAS and GLONASS](https://github.com/armel/uv-k10pro-firmware-custom/issues/18)

## Part 1: the problem and the fix

**Short version:** we bought three Quansheng UV-K10 Pro radios and all three have very poor GPS reception. I opened mine and found the thin GPS antenna cable squeezed between a diode and an inductor next to the USB-C port. I moved the cable a few millimetres to the side, and now the radio quickly finds many satellites, even in a room by a window where it did not work before. When I put the cable back, the fault came back. Later I found an even better route for the cable, and it is the one described in [The fix](#the-fix).

It is a hardware problem, not a firmware one: it is the same with the original firmware and with F4HWN. A teardown video shows another radio with the cable in the same place, so this may be a production problem.

![Before and after on the same terrace](images/07-terrace-before-after.jpg)

*Same radio, same terrace. Left, before: no GPS satellite in 45 minutes. Right, after: up to 4 GPS satellites at 40 dB and 7 BeiDou at 41 dB. The numbers are satellites / strongest signal in dB.*

### Symptoms

All three radios behave the same way:

- **Almost no GPS satellites.** Usually none, sometimes one weak one.
- **In the city, indoors or on a terrace,** it is almost impossible to get a position.
- **Even outdoors there is no fix,** with the original firmware and with F4HWN.
- **In rare cases the radio gets a fix from BeiDou alone.** Then the position is poor (HDOP 9.4) and the altitude is wrong. Mine showed 0 to 3 m, which is far too low for my location.

My phone, on the same terrace, saw 8 GPS satellites.

After I moved the cable, my radio finds many satellites quickly, with the case closed, in a city room by the window. Before that it did not work there at all.

### What I found inside

![Pinched GPS antenna cable](images/01-cable-as-found.jpg)

*The GPS antenna cable as I found it: pushed between the SS14 diode and the 2R2 inductor.*

The GPS antenna is the small brown ceramic block at the top of the radio. Its cable runs under the display and comes out exactly where these parts are.

![Opened radio](images/08-opened-radio.jpg)

*The opened radio with the GPS antenna and its cable taken out. My board is marked K8-V7.0 / WP21.*

The pressure left dents in the cable:

![Dents in the cable](images/05-cable-dents.jpg)

### Proof: only the cable was moved

![Same radio, cable on and off the diode](images/04-same-radio-cable-moved.jpg)

*Left: cable put back over the diode. Right: cable moved off it.*

| Cable position | Time | GPS (best) | BeiDou (best) |
| --- | --- | --- | --- |
| Put back in the original place | 37 s | 1 satellite, 33 dB | none |
| Antenna and cable outside the radio | 128 s | 4 satellites, 39 dB | 2 satellites, 40 dB |
| Back inside, cable moved aside | 135 s | 5 satellites, 39 dB | 4 satellites, 38 dB |
| Same, case closed | 118 s | 6 satellites, 39 dB | 4 satellites, 36 dB |

The times are not equal, so do not compare the exact numbers. The difference is still clear, and with the pinched cable the radio stayed deaf in much longer tests as well.

The firmware's own GPS Info screen shows the same:

![GPS Info before and after](images/06-gps-info-before-after.jpg)

*Before: 4 satellites, BeiDou only, HDOP 9.4. After, with the case closed: 11 satellites, HDOP 1.0.*

### The same cable route in another radio

This teardown video shows another radio, at about 25 minutes: https://youtu.be/Ff2_Aq6LheE?t=1500

![My radio next to the one in the video](images/03-same-routing-in-video.jpg)

*Left: my radio. Right: frame from the video. The inductor is a different one (4R7 instead of 2R2), but the cable goes over the same diode.*

The cable in the video also looks deformed at that point. I do not know how well the GPS works in that radio, so this shows the same cable route, not the same fault.

### The fix

*Updated on 26 December 2026 with a better cable route.*

The best route I have found does not go under the display at all. There is a groove along the right side of the display, and the cable fits in it perfectly.

![Better route for the GPS cable](images/15-better-cable-route.jpg)

*From the antenna (1), along the groove beside the display (2), behind the USB-C port (3), to the GPS connector (4). The cable is now away from the diode and the inductor.*

Opening the radio may affect your warranty. If yours is new, you may prefer to contact the seller first.

1. Remove the battery and open the radio. Be careful with the speaker wires and the flat cable between the two halves.
2. Unplug the small gold GPS connector near the USB-C port and gently take the cable out from under the display.
3. Pass the cable through the opening next to the antenna, then lay it in the groove beside the display.
4. Bring it down behind the USB-C port and plug the connector in again. It must sit flat, not tilted.
5. Lead the speaker and microphone wires to the side, so that they do not pass under the GPS connector.
6. Check the cable for damage. If the outer jacket is cut, insulate that spot, for example with Kapton tape.
7. Close the radio and check that nothing presses the cable or the connector. Then test the GPS.

![Cable in the groove beside the display](images/16-groove-beside-display.jpg)

*The opening next to the antenna and the groove beside the display.*

#### Keep the other wires away from the GPS connector

In my radio the speaker and microphone wires passed under the GPS connector. With the wires there I noticed interference again.

![Wires under the GPS connector, before and after](images/14-wires-under-connector.jpg)

Once, when I opened the radio, the connector was also pressed down on the cable side and slightly tilted. The edges of the front cover may press on it when the radio is closed. I cannot confirm this, but it looks quite possible.

With the new route I opened and closed the radio several times. Nothing touches or pulls the cable, and the conductive pad on the front cover still rests on the USB-C port as it should.

![Conductive pad on the front cover](images/17-shielding-pad.jpg)

#### Result with the new route

![GPS Info with the new route](images/18-gps-info-better-route.jpg)

*Indoors, by a window, with the case closed: 15 of 17 satellites in use (GPS 9, BeiDou 6), HDOP 0.8. The radio finds them quickly.*

With my first fix I had 11 of 14 satellites and HDOP 1.0. The two tests were on different days, so the satellites in the sky were not the same. The new route is not proven to be better by these numbers alone, but it keeps the cable free from pressure. The radio now also receives GLONASS, which it did not do properly before (see [Part 2](#glonass-works-after-the-new-cable-route)).

#### My first fix

At first I only moved the cable off the diode, to the side away from the USB-C port. This also worked well, but the cable still goes under the display and close to the other parts.

![First fix, cable moved aside](images/02-cable-rerouted.jpg)

### What I do not know

- **The exact reason.** It could be the pressure on the cable, noise from the parts next to it, or both. Permanent damage is unlikely to be the main cause, because the same dented cable works well once it is moved.
- **How much the wires under the GPS connector matter.** I noticed interference with them there, but I have not measured it separately.
- **How many radios have this.** All three of ours have the same symptoms, but so far I have opened and repaired only mine. The radio in the video has the same cable route.

If you have a UV-K10 Pro with weak GPS, please check this spot and write what you find: the board marking, the inductor marking, and the satellite count before and after.

---

## Part 2: what the GPS module can really receive

**Short version:** the module receives **GPS, BeiDou, SBAS and GLONASS**, although it is sold as a GPS + BeiDou version. GLONASS started to work properly only after I improved the cable route.

| System | Result on my radio |
| --- | --- |
| GPS | Works, up to 40 dB |
| BeiDou | Works, up to 43 dB |
| SBAS | Works, one satellite, steady at 33-34 dB |
| GLONASS | Works after the new cable route, up to 31 dB |
| Galileo | This module has no command for it |
| QZSS | Command sent, but the satellites are over Asia and Oceania, so I cannot test it from Bulgaria |

These are results from one radio, after I repaired its antenna cable. That repair is described in part 1 above.

### The module

The module answers with this:

```
Chip:     AT6558-5N-31-0C510800
Firmware: URANUS5,V5.3.0.0
Built:    2020-04-28 13:43:10
Speed:    9600 baud
```

It is an ATGM336H. The `-31` in the name means that it is sold as a GPS + BeiDou version. The versions with GLONASS are `-51` and `-71`. I wanted to know if the `-31` can do more than its name says.

### The app: GNSS Test

I made a small app for the F4HWN Fusion v8 firmware. It asks the module what it is, turns on every system that has a command, and shows what is really received.

![The four pages of GNSS Test](images/10-app-pages.jpg)

*Pages 1 to 3 are photos of my radio. Page 4 is from an emulator, with sample data.*

- **Systems:** satellites and strongest signal, now and best so far, with a result: `YES`, `WEAK` or `NO`.
- **Chip:** the chip, its firmware and the active mode.
- **Satellites:** number, best signal and seconds received. A black square means the satellite is being received now.
- **Terminal:** the raw lines from the module and the commands sent to it.

| Key | What it does |
| --- | --- |
| `MENU` | Next page |
| `1` to `7` | Choose the systems: `3` GPS + BeiDou, `4` GLONASS only, `7` all three |
| `0` | Cold start |
| `EXIT` | Back to GPS + BeiDou and leave the app |

**Leave the app with `EXIT`, not by turning the radio off.** The module can remember the last mode, even GLONASS only, and then GPS seems dead. If that happens, open the app again and press `EXIT`.

It needs a UV-K10 Pro with F4HWN Fusion v8. Do not connect anything to the K-plug while it runs. It does not transmit, and it writes nothing to the module's flash memory.

### The commands

The module uses CASIC commands. Each one ends with `*`, a checksum, and CR LF.

| Command | What it does |
| --- | --- |
| `$PCAS04,3*1A` | GPS + BeiDou, the normal mode on my radio |
| `$PCAS04,7*1E` | GPS + BeiDou + GLONASS |
| `$PCAS04,4*1D` | GLONASS only |
| `$PCAS15,4,FFFF*31` | SBAS, satellites PRN 120-135 |
| `$PCAS15,4,7FFFF*06` | SBAS, satellites PRN 120-138 |
| `$PCAS15,5,1F*47` | QZSS |
| `$PCAS06,0*1B` | Ask for the firmware version |
| `$PCAS06,1*1A` | Ask for the chip name |
| `$PCAS06,2*19` | Ask for the active mode (`G` GPS, `B` BeiDou, `R` GLONASS) |
| `$PCAS10,2*1E` | Cold start |

In `$PCAS04` the numbers add up: 1 is GPS, 2 is BeiDou, 4 is GLONASS. `$PCAS15` needs module firmware V5.2 or newer.

`$PCAS00` saves the settings to flash. I never send it, so nothing is changed permanently.

Source: [CASIC protocol specification (PDF)](https://espruino.com/forumattachments/68b597874e0a617692ebebc6a878032f76b34272.pdf)

### SBAS: worth having

![SBAS is received](images/11-sbas.jpg)

After the two SBAS commands the module received one SBAS satellite, steady at 33-34 dB, in two separate runs. In Europe this should be EGNOS. SBAS sends corrections for GPS and uses the same frequency.

- **In GPS Info** an SBAS satellite should appear in the GPS list with a number from 33 to 51. That is its PRN minus 87, so EGNOS 123 is 36 and EGNOS 136 is 49.
- **Not tested:** if SBAS is already on without my commands, and how much it improves the position.

The F4HWN v8 firmware does not send any SBAS command. If SBAS turns out to be off by default, one extra line when the GPS starts would be enough to turn it on.

### GLONASS: works after the new cable route

*Corrected on 26 December 2026. Before, I wrote here that there was no point in using GLONASS.*

![GLONASS on the radio and on the phone](images/19-glonass-radio-and-phone.jpg)

*Indoors, by a window. The phone picture is from about the same time.*

With all three systems turned on (key `7`), the radio showed five GLONASS satellites at once, 328 seconds after the start:

| Satellite | Best signal | Received for | On my phone |
| --- | --- | --- | --- |
| 08 | 30 dB | 296 s | yes, the strongest |
| 23 | 29 dB | 321 s | yes, second strongest |
| 14 | 25 dB | 182 s | yes |
| 24 | 24 dB | 5 s, just found | yes |
| 22 | 21 dB | 3 s, just found | no, probably a false hit |

A minute and a half later 08, 23 and 14 were still received, 24 had reached 33 seconds, and 22 had disappeared.

It also works with GLONASS only (key `4`). The app said `YES` after 43 seconds, and satellites 23 and 08 were received almost all the time:

![GLONASS only](images/20-glonass-only-works.jpg)

#### The first tests, before the new route

One day earlier, with my first cable fix, the result was very different:

- **With all three systems,** satellite 08 was received for only 226 of 1938 seconds, 07 for 74, and the others for 1 to 20.
- **With GLONASS only,** after a cold start, there was nothing at all in 23 minutes, although the mode was active.

![The first GLONASS tests](images/12-glonass.jpg)

GPS and BeiDou worked well at the same time. The biggest change since then is the route of the antenna cable and of the wires under the GPS connector, so I think that interference there affected GLONASS the most. I have not proven it: the place and the satellites were also different.

#### Is it useful?

I do not know yet if the module uses GLONASS for the position, or only shows the satellites. GPS + BeiDou already give me 15 satellites and HDOP 0.8 by a window, so for everyday use I leave it at that. GLONASS may help where few satellites are visible.

### Try it on your radio

[GNSSTest-0.5.zip](GNSSTest-0.5.zip) has the app, a short manual and the source code. Install `GNSSTest-0.5.app` with UV Studio, go to a place with open sky and wait 5 to 6 minutes.

One known problem: in GLONASS only mode after a cold start, the bottom line stays on `SEARCHING` and never changes to `NO SIGNAL`.

I would like to see results from other radios, especially if your chip page shows something other than `-31`.

73, Georgi LZ1WOW
