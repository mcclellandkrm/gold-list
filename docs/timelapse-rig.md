# Construction and refurb time-lapse: three tiers

A progress time-lapse is an add-on to a job already won. The client gets
something to post monthly; you get a second deliverable off one site visit.
Pick the tier by **where the power is**, not by image quality. Power is what
kills these rigs, not the camera.

---

## Tier 1 — PoE camera. Indoor fit-outs and anywhere with a socket.

**Roughly £55 to £75, and the default choice.**

A Reolink RLC-810A does time-lapse onboard to its own microSD card, so there
is no server, no scripting and nothing to assemble afterwards. One ethernet
run carries power and data both ways, which means no battery to change and no
mains socket at the camera end.

- Reolink RLC-810A, 4K, around £55 new and £30 to £40 used
- Single-port PoE injector, £10 to £15. A switch is only needed for a second
  camera; the site's own switch will do if it has one
- microSD, 128GB or 256GB
- Outdoor-rated Cat5e or Cat6 to reach a socket

4K matters here because it lets you crop and pan in post from a fixed camera,
which is the difference between a clip and something the client will actually
share.

**If you want to check framing from home,** set FTP upload instead of or
alongside the card. The interval is configurable down to 2 seconds, so one
frame every 10 or 15 minutes is well inside range. Two things to know: Reolink
does not support SFTP, only plain FTP, so do not point it at anything that
matters without thinking about it. And battery-powered Reolink models do not
support an FTP interval at all, so this has to be the wired one.

**Where it falls down:** no HDR worth the name. A bright window against a dark
interior will clip in a way a dedicated camera handles.

---

## Working out the interval

Video runs at 25 frames a second, so a two-minute film is 3,000 photos. That
number stays roughly the same whatever the job length, so the interval is
just the job divided into 3,000 frames.

Shooting nine daylight hours a day:

| Job length | Interval | Frames | Finished video |
|---|---|---|---|
| 2 weeks | every 3 min | ~2,500 | ~100 sec |
| 1 month | every 6 min | ~2,700 | ~110 sec |
| 3 months | every 15 min | ~3,200 | ~130 sec |
| 6 months | every 30 min | ~3,200 | ~130 sec |
| 1 year | every hour | ~3,300 | ~130 sec |

Shorter job, shorter interval. If in doubt go slightly faster than the table:
you can always drop every second frame afterwards, but you cannot invent one
that was never taken.

**Shoot daylight only.** Running 24/7 means half the frames are black and the
result strobes. On a Reolink, turn off Finish Capture Automatically and set a
Daily Schedule instead, roughly 7am to 6pm.

### The two things that actually ruin these

**Movement.** One nudge and the sequence jumps for the rest of the job, with
no fixing it in post. Mount to something permanent. Never to scaffolding,
hoarding or a site cabin that is coming down halfway through.

**Framing for the wrong moment.** Compose for the finished building, not the
empty site. The classic mistake is framing tightly on bare ground in week one
and losing the roofline by week twelve. Pull wider than feels right, and
remember 4K lets you crop back in later.

On a Reolink, back up and format the SD card before enabling time lapse.

---

## Tier 2 — Spare DSLR. Short runs where you want real image quality.

**Effectively free if the body is already sitting in a drawer.**

A body on a tripod with an intervalometer gives far better images than any
PoE camera, and losing a £60 camera off a site hurts less than losing a £680
one. It is the right call for a two or three week fit-out where you can get a
socket and lock a door.

- Spare body, lens at its sharpest aperture, manual focus taped off
- Dummy battery and mains adapter. **This is the whole problem.** A DSLR
  battery lasts a day or two, so without mains this tier does not exist
- External intervalometer remote, £12 to £20, for bodies with no built-in timer
- Aperture priority so exposure tracks the changing light
- Something weatherproof if it is going outdoors

Shutter wear is not the issue people think. One frame every ten minutes over
ten daylight hours is about 1,800 a month, so a six-month job is around 11,000
actuations against a shutter rated far higher.

---

## Tier 3 — Dedicated camera. Open sites with no power.

**£680 and up, and the only tier worth renting rather than buying.**

Brinno BCC2000 and the Enlaps Tikee range exist for one case: a site with no
power and no network, running for months. Brinno quote up to a year on
batteries, which is the one thing neither tier above can do. Prices here go
up year on year rather than down, so this is the opposite of everything else
on the Gold List.

Rent it for the job that needs it. Buying one means £680 sitting idle between
greenfield projects, and most work is refurbs with power.

---

## Choosing, in one line each

- **Socket or network anywhere nearby** → Tier 1. This is most jobs.
- **Short run, image quality matters, door locks** → Tier 2.
- **Open ground, no power, runs for months** → Tier 3, and rent it.

## Quoting it

Price it as an add-on to a walkthrough or video job, not a service of its own.
The cost is one extra site visit to mount it, one to collect it, and an
afternoon assembling the footage. The hardware is a one-off that pays for
itself on the first job and then runs free.
