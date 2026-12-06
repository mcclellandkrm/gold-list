# Time-lapse crib sheet: Canon 200D

Use the plug-in intervalometer, not the camera's own Time Lapse Movie mode. The 200D has no stills intervalometer: its built-in mode hands back a finished MP4 with no frames to keep, and will not let you go slower than 1/30, which is the one shutter speed range you need indoors.

## Camera settings

Lock everything. The camera must make no decisions of its own between frames.

| Setting | Set to | Why |
| --- | --- | --- |
| Mode | M | Any auto mode re-meters as someone crosses frame, and that shows up as flicker |
| Shutter | 1/30 or slower | UK mains lighting pulses 100 times a second. Faster than 1/60 and frames come out randomly brighter and darker |
| Aperture | f/5.6 | Enough depth to hold the whole room sharp |
| ISO | 400 | On a tripod you buy light with a slow shutter, not with ISO |
| White balance | Tungsten, never Auto | Auto drifts a little every frame |
| Focus | Manual, then tape the ring | Autofocus hunts and shifts between frames |
| Quality | JPEG, Medium | RAW fills the card and slows the camera down for no gain |
| Image review | Off | Pure battery drain |
| Auto power off | Disabled | Otherwise it sleeps between frames |
| Lens IS switch | Off | Useless on a tripod and it drains the battery |

The slow shutter is deliberate. People moving through frame blur slightly, which reads far better than everyone frozen mid-step.

## Interval and frame count

One piece of arithmetic sets the interval. Video runs at 25 frames a second, so you are always shooting somewhere between 700 and 3,000 frames whatever the job. Divide the job's length by the frames you want.

| Job | Runs for | Interval | Frames | Finished clip |
| --- | --- | --- | --- | --- |
| Function room set-up | 3 hours | 15 sec | 720 | 29 sec |
| A single fit-out day | 8 hours | 30 sec | 960 | 38 sec |
| Driveway install | 2 days, 8h daylight | 1 min | 960 | 38 sec |
| Two-week fit-out | 14 days, 9h | 3 min | 2,520 | 100 sec |
| Three-month build | 90 days, 9h | 15 min | 3,240 | 130 sec |

Shorter job, shorter interval. When in doubt go slightly faster than the table: you can always drop every second frame afterwards, but you cannot invent one that was never taken.

On anything running more than a few hours, shoot daylight hours only. Running through the night means half your frames are black and the result strobes.

## The remote, and before you leave

The unit is an RST-7001: 2.5mm jack, 1.2m cable, two AAA batteries that do not come with it. Its compatibility list stops around the 1400D and does not name the 200D, which is only because the list is old. The 200D takes the same 2.5mm socket, so it fits.

Three settings do the work:

- **INTVL** is the gap between shots. The number from the table above.
- **N** is how many shots. Set this to unlimited (`--` or `00`), never a number. It caps around 399, so a job needing 700 frames stops dead on you and you find out when you collect the camera.
- **DELAY** stays at zero.

Then press Timer Start.

- [ ] AAA batteries in the remote, spares in the bag
- [ ] Camera battery charged, spare charged too
- [ ] Card formatted, and big enough
- [ ] All ten camera settings above checked
- [ ] Frame composed wider than feels right
- [ ] Focus set manually, ring taped
- [ ] Ten-minute test run at home, frames confirmed on the card
- [ ] Tripod on something solid, not a floor people walk across

## What ruins a time-lapse

None of these are the camera's fault, and none can be fixed afterwards.

**The tripod moves.** One nudge and the sequence jumps for the rest of the job. Mount to something permanent, never scaffolding, hoarding or a trestle that is coming down halfway through.

**Framed for the wrong moment.** Compose for how the room or site looks at the end, not at the start. The classic mistake is framing tightly on an empty space in hour one and finding the finished thing out of shot by hour three.

**Something was left on auto.** Auto white balance drifts, auto exposure re-meters, autofocus hunts. Each produces a different flavour of flicker and all of them are baked into the frames.

## For indoors specifically

Shoot at 1/30 or slower, as in the settings table. Canon's own manual warns that recording under flickering light can produce horizontal stripes and irregular exposure, which is exactly the mains problem the slow shutter solves.

If the job runs longer than a couple of hours and there is a socket nearby, a mains adapter beats swapping batteries. A 200D battery will not see out a full day of frames.
