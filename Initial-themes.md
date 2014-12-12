The six themes fall into two families, each with three color variations. The first, `designone`, comes in <span style="color:#036cb6">blue</span>, <span style="color:#d11242">red</span>, and <span style="color:#35bdb2">teal</span>. The second, `designtwo`, comes in <span style="color:#f8971d">orange</span>, <span style="color:#332a86">purple</span>, and <span style="color:#35bdb2">teal</span>.

The themes were designed by [John Balnaves][JB] for The Episcopal Church.

## Issues

### Duplicate files

Many files are duplicated within the themes:

* __29__ files are identical in all six themes
  * __9__ from [Starkers][S]
  * __13__ from [WPAlchemy][WPA]
  * __6__ custom using [WPAlchemy][WPA]
  * __one__ logo of The Episcopal Church (`img/logo.png`)
* __one__ file (`parts/shared/html-header.php`) is identical in five themes (all except `designtwo`)
* __14__ files are identical in the three `designone` themes
* __9__ files are identical in the three `designtwo` themes
* __3__ files are identical in `designtwo` and `designtwo_purple`
* __one__ file (`parts/shared/header.php`) is identical in `designtwo_purple` and `designtwo_teal` and
* __one__ file (`img/border.png`) is identical, oddly, in `designone` and `designtwo_teal`

### Thumbnail images

Thumbnail images included in these themes are not actual screen capture images. Instead, the `screenshot.png` in each theme displays The Episcopal Church logo superimposed on a "stained glass" texture resembling the theme's header background. As a result, `designone_teal` and `designtwo_teal` provide identical `screenshot.png` files.

## Third-party theme components

### Starkers

Some duplicate files appear to be based on Viewport Industries' [Starkers][S] v4.0. The Starkers theme is available under GPLv2.

### WPAlchemy

Other duplicate files appear to be based on Farinspace's [WPAlchemy][WPA] v1.5.2. The WPAlchemy framework is available under the [MIT license][MIT]. [Documentation][WPAdoc] is on the Farinspace website.

[WPA]: https://github.com/farinspace/wpalchemy
[WPAdoc]: http://www.farinspace.com/wpalchemy-metabox/
[MIT]: http://en.wikipedia.org/wiki/MIT_License
[JB]: http://johnbalnaves.com/
[S]: https://github.com/viewportindustries/starkers