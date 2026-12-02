# notchify

Hide the MacBook **notch** by giving your wallpaper a black menu-bar strip and rounded top corners, on **every desktop (Space)** at once.

It gets the look of apps like TopNotch with no app running in the background: it renders a new image file per wallpaper and points each Space at it.

## What it does

1. Reads your screen size and the notch height from the system, so the strip matches your exact MacBook model.
2. For each Space on the main display, takes its current wallpaper, scales it to fill the screen, and paints the area above the menu bar pure black (`0,0,0`), with rounded corners where the black meets the image.
3. Saves the results to `~/Pictures/Desktop Pictures/notched/` and switches every Space to its new image by editing the wallpaper store, then restarts `WallpaperAgent`.

Running it again is safe: it recognises its own output and starts from the original image, so the effect never stacks.

## Requirements

- A Mac with a notch, on a recent macOS (tested on macOS 27.2).
- [ImageMagick](https://imagemagick.org) 7: `brew install imagemagick`
- `python3` and `swift` (the Xcode command line tools: `xcode-select --install`).

## Usage

```bash
git clone https://github.com/antonio-padalino/notchify.git
cd notchify
./notchify          # corner radius 10pt
./notchify 14       # rounder corners
```

To use it from anywhere: `ln -s "$PWD/notchify" ~/.local/bin/notchify` (or any folder on your `PATH`).

Run it again after you change a wallpaper. Only static image wallpapers are handled; dynamic and video wallpapers are skipped.

## Undo

Before changing anything, the script backs up the wallpaper store to `Index.plist.bak` in `~/Library/Application Support/com.apple.wallpaper/Store/`. To go back, either pick your wallpapers again in System Settings, or restore the backup:

```bash
cd ~/Library/Application\ Support/com.apple.wallpaper/Store
cp Index.plist.bak Index.plist && killall WallpaperAgent
```

## Notes

- The wallpaper store layout isn't a public API. It has worked across recent macOS releases, but a future update could change it.
- Pairs nicely with [CCCover](https://github.com/antonio-padalino/cc-cover) if you also want the Control Center icon gone.

## License

[MIT](LICENSE)
