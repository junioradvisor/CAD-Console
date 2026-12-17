# CAD Console

A 911 dispatch training console for the juniors at Company 9 (MMP&W), Franklin
County, Pennsylvania.

Open `index.html` in a browser, or use the hosted copy:
<https://junioradvisor.github.io/CAD-Console/>

## What it does

Take the call, work the caller for what you need, pick a determinant, dispatch
the box, run the units through en route / on scene / available, and work the
radio — the way the county actually does it.

- **Call taking** — 22 scenarios, fire, EMS and rescue, weighted toward rural
  calls: manure pit, grain auger, combine fire, chimney, buggy wreck, woods
  fire, anhydrous leak, cattle on the road, generator CO.
- **Calling party** — 1st through 4th. A passer-by can't tell you whether the
  patient is breathing, and the console won't pretend otherwise.
- **Dispatch** — the Franklin County department roster, box areas, run cards,
  tone-outs and a spoken dispatcher.
- **Radio** — Motorola-style console, ops channels, maydays and evacuation.
- **Station board** — `#board`. Upcoming training and events on the bay wall,
  and it flips to the call when one drops.
- **Caller seat** — `#caller`. A real person plays the caller, with a crib
  sheet the trainee never sees.

## Running it

Everything is in the one file. The map needs an internet connection for its
tiles, and the live voice needs one to reach the other handset; the rest works
on a local copy with nothing but a browser.

Your setup — the roster, your tones, boxes, scenarios and board events — is
saved in the browser it's opened in. Admin → Data exports it so you can carry
it to another machine.
