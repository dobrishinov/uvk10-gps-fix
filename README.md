# Quansheng UV-K10 Pro: weak GPS and how to fix it

- [Part 1: the problem and the fix](#part-1-the-problem-and-the-fix)
- [Part 2: what the GPS module can really receive](#part-2-what-the-gps-module-can-really-receive), with the commands and the test app
- Test app for F4HWN Fusion v8: [GNSSTest-0.5.zip](GNSSTest-0.5.zip)

Discussion in the F4HWN firmware repo:
- [Weak GPS, pinched cable](https://github.com/armel/uv-k10pro-firmware-custom/issues/17)
- [GPS module, SBAS and GLONASS](https://github.com/armel/uv-k10pro-firmware-custom/issues/18)

## Part 1: the problem and the fix

**Short version:** we bought three Quansheng UV-K10 Pro radios and all three have very poor GPS reception. I opened mine and found the thin GPS antenna cable squeezed between a diode and an inductor next to the USB-C port. I moved the cable a few millimetres to the side, and now the radio quickly finds many satellites, even in a room by a window where it did not work before. When I put the cable back, the fault came back.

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

1. Remove the battery and open the radio. Be careful with the speaker wires and the flat cable between the two halves.
2. Find the thin black cable that goes to the small gold connector near the USB-C port.
3. Move it off the diode, to the side away from the USB-C port, so that nothing presses it.
4. Check the cable for damage. If the outer jacket is cut, insulate that spot, for example with Kapton tape.
5. Make sure the cable is not squeezed again when you close the case, then test once more.

![Cable moved aside](images/02-cable-rerouted.jpg)

*The cable after the fix.*

Opening the radio may affect your warranty. If yours is new, you may prefer to contact the seller first.

### What I do not know

- **The exact reason.** It could be the pressure on the cable, noise from the parts next to it, or both. Permanent damage is unlikely to be the main cause, because the same dented cable works well once it is moved.
- **How many radios have this.** All three of ours have the same symptoms, but so far I have opened and repaired only mine. The radio in the video has the same cable route.

If you have a UV-K10 Pro with weak GPS, please check this spot and write what you find: the board marking, the inductor marking, and the satellite count before and after.

---

## Part 2: what the GPS module can really receive

**Short version:** the module receives **GPS, BeiDou and SBAS**. It accepts the command for **GLONASS**, but does not receive it in any useful way, so there is no point in turning it on.

| System | Result on my radio |
| --- | --- |
| GPS | Works, up to 40 dB |
| BeiDou | Works, up to 43 dB |
| SBAS | Works, one satellite, steady at 33-34 dB |
| GLONASS | Command accepted, no useful reception |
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

### GLONASS: no point

![GLONASS test](images/12-glonass.jpg)

**With GPS + BeiDou + GLONASS**, some GLONASS numbers appear, but they do not stay. In 1938 seconds, satellite 08 was received for 226 seconds in total, 07 for 74, and the others for 1 to 20. In the same time GPS and BeiDou satellites with a similar signal were received almost without a break.

I also compared the numbers with my phone on two occasions, before the repair. The first time none of the three matched, the second time two of the three did. Once, with the antenna outside the radio, the app even said `YES` for GLONASS (3 satellites, 35 dB), but I never got that result again after the repair.

**With GLONASS only**, after a cold start, there was nothing at all in 23 minutes. The module confirmed that the mode was active (`NOW R`):

![Chip page in GLONASS only mode](images/13-glonass-only-chip.jpg)

In the test before that one, GPS and BeiDou were back less than 40 seconds after a cold start.

So for this module I would stay with GPS + BeiDou. The short GLONASS hits are probably false, but I cannot say for sure what they are.

### Try it on your radio

[GNSSTest-0.5.zip](GNSSTest-0.5.zip) has the app, a short manual and the source code. Install `GNSSTest-0.5.app` with UV Studio, go to a place with open sky and wait 5 to 6 minutes.

One known problem: in GLONASS only mode after a cold start, the bottom line stays on `SEARCHING` and never changes to `NO SIGNAL`.

I would like to see results from other radios, especially if your chip page shows something other than `-31`.

73, Georgi LZ1WOW
