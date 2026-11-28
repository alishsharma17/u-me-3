# u + me = <3

A terminal ASCII animation inspired by Olivia Rodrigo's "u + me = <3" from *you seem pretty sad for a girl so in love*.


The equation is handwritten in curly script lettering, stroke by stroke, in pastel and blush pink. Then the `<3` melts into a big pulsing heart. It loops every 8 seconds.

**Watch it on TikTok:** [the original video](https://www.tiktok.com/@alishsharma/video/7712307150307003662)
**Follow for more coding and music projects:** [@alishsharma](https://www.tiktok.com/@alishsharma)

## Run it

```bash
python3 u_plus_me.py
```

Press `Ctrl+C` to stop. Your cursor and screen come back the way they were.

Works best full screen. It scales to any terminal size, and it was tuned for about 200x56 (a full-screen MacBook terminal).

## Requirements

- Python 3.8+
- No dependencies, standard library only
- A terminal with 256-color support (macOS Terminal, iTerm2, most Linux terminals)

## How it works

- Every letter is built from cubic Bézier strokes with curls, ball-end serifs and thick/thin pen widths
- Strokes are rasterized into ASCII characters with soft, anti-aliased edges
- Runs at 60 FPS, and each frame is built in memory and written in one go
- The heart is drawn from a distance field, so its shading and edges stay clean while it pulses

## Timeline

| Time | What happens |
|------|--------------|
| 0 to 2s | `u +` is drawn |
| 2 to 4s | `me =` is drawn |
| 4 to 5s | `<3` is drawn |
| 5 to 6s | `<3` turns into a heart |
| 6 to 8s | The heart pulses, then fades and loops |

## Using this code

You're welcome to use it, remix it and post your own version. If you do:

- **Tag me** [@alishsharma](https://www.tiktok.com/@alishsharma) on TikTok so I can see it
- **Credit me** in your caption or description, something like "code by @alishsharma"
- **Link back** to this repo or [the original video](https://www.tiktok.com/@alishsharma/video/7712307150307003662)
- **Star the repo** if you liked it

I'd love to see what you make with it.
