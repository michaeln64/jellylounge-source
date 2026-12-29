# JellyLounge brand

![The JellyLounge logo: a lilac lounge chair, darker towards the top, with an orange play button in its seat](opening-screen.png)

## Colours

![The six colours](colours.png)

| Colour | Hex | RGB | What it's for |
|---|---|---|---|
| Wine red | `#8C2243` | 140, 34, 67 | The soft glow from the foot of the logo's background and of every page |
| Wine purple | `#683974` | 104, 57, 116 | The soft glow from their left side |
| Night | `#1E1424` | 30, 20, 36 | What's behind both, and behind every page. Dark text on orange or lilac |
| Orange | `#EB9A5A` | 235, 154, 90 | "Lounge", the play button and the chair's legs. In the app, whatever has the focus |
| Lilac | `#B9ACF0` | 185, 172, 240 | "Jelly" and the chair. Its seams are `#8F7FD0`, and its edges darken to `#7463B8` at the top |
| White | `#F2F2F2` | 242, 242, 242 | Text |

Small text is white on wine red and wine purple. Orange and lilac are only for big words there. On night all
three are easy to read, and on white only night is.

The app has a few more shades for its pages, in `src/source/theme/builtInTheme.bs`.

## Logo

Each one is an SVG, which stays sharp at any size, and most have a PNG of the same.

| File | Use it for |
|---|---|
| `logo-wide` | Most places, on a dark background |
| `logo-stacked` | Narrow places, on a dark background |
| `logo-wide-dark` | A white or light background |
| `logo-wide-white` | A dark background, when there's only one colour |
| `chair` | Where the name is already written next to it |
| `square` | A profile picture or an app icon |
| `tile` | The app's tile on the Roku home screen |
| `tile-small` | The same on a 720p Roku. It has fewer seams. SVG only |
| `opening-screen` | What shows while the app starts |
| `opening-screen-small` | The same on an old, squarer television. SVG only |
| `background` | The background without the logo |

Leave some room around the logo, about as much as the height of the "J". Don't stretch it, tilt it or change its
colours.

## Font

[Figtree](https://github.com/erikdkennedy/figtree), in Bold for the name. It's free to use, under the SIL Open Font
License. The files are in `src/fonts`. In the logos the name is drawn as shapes, so they don't need it.
