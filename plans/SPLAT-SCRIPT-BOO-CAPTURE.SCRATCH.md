# Article gameplay capture

Captured 2026-12-26 from https://splatlabs.games/playgrounds in a separate installed Chrome session, using the existing help-shots Playwright dependency and the course-video CDP screencast approach. No production game was saved or published.

Exact Character script, checked before and after recording:

```text
when I see the {Hero}
  say "Boo!"
  chase the {Hero}
```

The default Adventure playground uses Cooper and a slime in Village. Keyboard movement demonstrates the chase. The 5.1-second recording is cropped to the actual game canvas, 704 by 514 pixels. No simulated game frames, added speech, or audio. FFmpeg conversion uses 15 fps, animated WebP quality 84, and a palette-optimized GIF. The still is from the same recording session and is shown when reduced motion is requested.

Assets: images/splat-script-boo-playground.webp, images/splat-script-boo-playground.gif, images/splat-script-boo-playground-still.webp.
