<p align="center">
  <img src="docs/icon.png" width="112" alt="catsync icon: a pixel cat in sunglasses">
</p>

<h1 align="center">catsync</h1>

<p align="center">Sprite sheet + voice → <b>a cat that talks</b></p>

<p align="center">
  <a href="https://alejandruxxug.github.io/Catsync/"><img src="https://img.shields.io/badge/open%20it-in%20your%20browser-ff4fa3" alt="Open it in your browser"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-4fd1c5" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/one%20file-no%20dependencies-14161a" alt="One file, no dependencies">
  <img src="https://img.shields.io/badge/works-offline-14161a" alt="Works offline">
</p>

<p align="center">
  <a href="#try-it">Try it</a> ·
  <a href="#what-it-does">Features</a> ·
  <a href="#go-live">Go live</a> ·
  <a href="docs/GUIDE.md">Guide</a> ·
  <a href="CONTRIBUTING.md">Contributing</a>
</p>

![catsync: a pixel cat moving its mouth in time with a voice](docs/banner.gif)

Drop in a sprite sheet and a recording. catsync listens to how loud the voice is, picks the right mouth for every frame, and gives you a transparent animation to drop over footage in your editor. Or point it at your mic and pop the cat out into its own window for a stream.

It was built for the cats in a class video about compilers. It works on any sprite sheet.

<table>
  <tr>
    <td colspan="2"><img src="docs/editor.png" alt="The editor: the cat, its waveform and the controls"><br><sub><b>The editor</b>: press Load demo and the whole pipeline runs</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/slicing.png" alt="A sprite sheet with a grid over its four cells"><br><sub><b>Slicing</b>: it finds the grid, you drag it if it's off</sub></td>
    <td width="50%"><img src="docs/align.png" alt="Two frames on top of each other in the align panel"><br><sub><b>Onion skin</b>: line up frames that drifted</sub></td>
  </tr>
</table>

## Try it

**[Open catsync](https://alejandruxxug.github.io/Catsync/)**, or download [`catsync.html`](https://github.com/alejandruxxug/Catsync/raw/main/catsync.html) and double-click it. It's the same app: one HTML file, vanilla JS, no build step, no server. Nothing you load leaves your machine, because there's no network code in it at all.

1. Press **Load demo** to see it work before you have your own art.
2. Drag in a talking sprite sheet, **quietest mouth first**. Two frames or more.
3. Press **Record**, or drag in a WAV or MP3.
4. Play, tune, export.

## What it does

- **Records in the page,** with auto gain, noise suppression and echo cancellation off, because they flatten the loud and quiet parts the mouth follows.
- **Slices messy sheets:** margins, gutters and sizes that don't divide evenly.
- **Aligns frames** with a ghost of the last one, by hand or by itself.
- **Reframes** by dragging the cut while the cat is moving.
- **Exports** numbered transparent PNGs for Premiere, Resolve or CapCut, or a WebM to chroma-key.
- **Goes live** from your mic.

Why each part works the way it does is in [the guide](docs/GUIDE.md).

## Go live

Skip the audio file. Load a sheet, press **Go live**, and the mic moves the cat in a window of its own. In OBS, add it as a window capture and key out the background. More in [the guide](docs/GUIDE.md#live).

## Contributing

Ideas, bugs and very strange cats are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE). Take it, change it, ship it.
