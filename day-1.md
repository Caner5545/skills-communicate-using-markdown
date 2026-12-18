# Täglich lernen

## Routine
- [ ] Im [github blog](https://github.blog/) finden Sie Themenvorschläge.
- [ ] Erfahre mehr über [GitHub Pages](https://skills.github.com/#first-day-on-github).
- [ ] Meinen ersten Blogbeitrag in eine richtige Webseite umwandeln.

## Übersicht
Convert an image or video from dark mode to light mode using [ffmpeg](https://www.ffmpeg.org)

    
  ```bash
ffmpeg -i input.mp4 -vf "negate,hue=h=180,eq=contrast=1.2:saturation=1.1" output.mp4
```
