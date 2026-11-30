# Android remote viewport panning

The session toolbar now has a separate **Pan** toggle next to **Cursor / Hover / Drag**.

- **Pan ON**: Drag one finger in any direction to translate the *displayed remote image*, without sending cursor, click, or wheel events to the remote session. A two-finger gesture can pan and pinch-zoom the viewport simultaneously. There are no centering clamps, including when the remote image is smaller than the Android viewport.
- **Pan OFF**: The selected normal touch/mouse mode resumes unchanged. In this mode, two-finger drag still scrolls the remote desktop and two-finger tap still performs a right click.
- **Reset**: While Pan is ON, tap the circular-arrow icon beside Pan to restore the original fit-to-screen scale and centered position.
- The viewport position is retained when toggling Pan or showing/hiding keyboards. A single reset returns to the default placement. Hardware mouse events still work in the usual way.

## Manual test checklist

1. In landscape orientation, open the Android software keyboard; turn on Pan and drag the remote image above the keyboard, and left/right as needed.
2. With the remote scaled down to 0.2x, confirm the image can still be dragged on both axes without snapping to the middle.
3. While Pan is ON, drag one/two fingers over the remote image: there should be no remote mouse click, mouse drag, or scrolling.
4. Turn Pan OFF and confirm normal Cursor, Hover, Drag, two-finger scrolling, and right-click still work.
5. Pan, show/hide the keyboard, then tap Reset and check scale and placement return to the original fit.
