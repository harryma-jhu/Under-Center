# Under Center

A quarterback training game that runs in the browser. Pick a play, choose the defense, take the snap from behind the line, then see when each receiver was open.

## Play it

Open `index.html` in a browser. There is nothing to install or build.

## What's in it

- **Practice:** choose both the play and the defense
- **Drive:** start at midfield with downs, field goals and a hidden defense that adapts to what you call
- **Pass plays:** nine built in, plus a designer for drawing your own
- **Play-action plays:** crossers, post, seams and a bootleg, plus a run fake option in the designer
- **Run plays:** inside zone, outside zone, power, halfback draw, zone read, quarterback draw and quarterback sneak
- **Defenses:** Cover 0, 1, 2, 3, 4 and 6, Tampa 2 and 2-Man, with blitzes, press corners and pre-snap disguises
- **Helmet view:** the quarterback's eye height, a narrow field of view and a facemask
- **Review:** a 2D overhead replay, a 3D replay with a free camera, a catch-chance timeline for each receiver and a decision score
- **Report:** results by coverage, saved in the browser

## Controls

| Action | Keyboard and mouse | Phone |
|---|---|---|
| Snap | Space | Snap |
| Look around | Move the mouse | Drag the field |
| Throw hard | 1 to 5, or click a receiver | Tap a number |
| Throw high and soft | Hold, then let go | Hold, then let go |
| Move | W, A, S, D | Left, Right |
| Run, or keep on a zone read | R | Run, Keep |
| Go down safely | Space | Go down |
| Throw it away | T | Away |

In the 3D replay, drag to look, use W, A, S and D to fly, E and Q to go up and down, and the scroll wheel or a pinch to move in and out. Space pauses.

## Code

Everything is in `index.html`: styles, markup and script. In the script, the simulation (`newRep`, `step`, `stepRun`, `throwBall`) does no drawing, so it can be tested on its own. `callDefense` picks the defense in Drive mode from your recent calls.

`tests/runs.py` simulates every run play against every coverage and prints the average gain, with low, middle and high results:

```
pip install playwright
playwright install chromium
python tests/runs.py
```

Player speeds and catch chances are estimates, not real football data.
