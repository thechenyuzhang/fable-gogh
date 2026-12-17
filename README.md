# 抹茶堂（初夏モード） · A café at golden hour

Step into the garden and look back at the café. A screenshot can suggest how the light falls on the counter. Walk through the doorway and the beams, windows and shadows have to line up from the other side too.

![Timber beams, matcha sweets and warm light at the café doorway](screenshot.png)

## From reference to scene

The room in [gogh.gg](https://gogh.gg) provided the visual reference. The [three.js](https://threejs.org/) reconstruction builds geometry, wood grain, wall drawings, lettering and leaves in [one HTML file](index.html). Search for `updatables` to follow the wind chimes, swimming fish and spinning record. The sun sets the mood independently of the viewer’s local clock.

The doorway illustrates a deliberate simplification. A rectangular opening controls passage through the wall. Inside, the camera can move through furniture, so it is easy to inspect a detail from a tight angle.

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

Follow the light under the 抹茶堂 sign onto the porch. Turn around and compare the view through the doorway with the view through the shoji windows.

<details>
<summary>Compare two lighting passes and test navigation</summary>

Append one of these fragments to the scene URL and reload between views.

| Camera and light | URL fragment |
| --- | --- |
| Fixed viewpoint | `#cam=-4.6,1.65,-2.4` |
| Same framing, shadows disabled | `#cam=-4.6,1.65,-2.4&noshadow` |

Optional fourth and fifth camera values set yaw and pitch in radians. Add `&probe` to display the nearest objects along several camera rays. The camera stays fixed while animation continues.

For a quick navigation check, hold W and switch away from the tab.
Returning should leave the camera still until you press a key again.
When the view is unlocked, dragging should stop on a mouse release or
when the window loses focus.

</details>
