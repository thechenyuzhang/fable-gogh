# 抹茶堂（初夏モード） · A café at golden hour

Step through a timber-framed café, past a counter of matcha sweets, and
look back from the garden. This [three.js](https://threejs.org/) study
reconstructs a room from [gogh.gg](https://gogh.gg) using screenshots as
visual references. The interesting problem was how to make a still view
feel inhabited when the camera moves.

![The café interior and warm light at the doorway](screenshot.png)

## Take a short walk

Open [index.html](index.html) locally in a desktop browser with WebGL.
There is no build step. The page imports three.js 0.170.0 from jsDelivr,
so allow network access for that dependency. If local module loading is
restricted, run `python3 -m http.server 8000 --bind 127.0.0.1` here and
visit [the local scene](http://127.0.0.1:8000/).

| Control | Action |
| --- | --- |
| Click, then move the mouse | Look around with pointer lock |
| Hold the left mouse button and drag | Look around when pointer lock is unavailable |
| W / A / S / D | Move forward, left, back or right |
| E / Q | Rise or descend |
| Shift | Move faster |
| Esc | Release pointer lock |

Follow the light under the 抹茶堂 sign onto the porch. Turn around and
compare the view through the doorway with the view through the shoji
windows. The wall test uses a rectangular opening. Movement is free
inside the room, so furniture is not a physical obstacle.

## Look inside the implementation

The geometry, wood grain, wall doodles, leaves and lettering are generated
in the page. Look for `updatables` to trace the moving details, from
swimming fish and wind chimes to the spinning record. The sun and sky
set the atmosphere while the HUD clock uses the viewer's local time.

For a quick navigation check, hold W and switch away from the tab.
Returning should leave the camera still until you press a key again.
When the view is unlocked, dragging should stop on a mouse release or
when the window loses focus.

To compare two lighting settings from the same viewpoint, append
`#cam=-4.6,1.65,-2.4` to the URL, then add `&noshadow`. The optional fourth
and fifth camera values set yaw and pitch in radians. A fixed camera
keeps the framing steady while the animation continues. Add `&probe`
to display the nearest objects along several camera rays.
