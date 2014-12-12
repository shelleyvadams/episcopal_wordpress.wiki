The six themes fall into two families, each with three color variations. The first, `designone`, comes in <span style="color:#036cb6">blue</span>, <span style="color:#d11242">red</span>, and <span style="color:#35bdb2">teal</span>. The second, `designtwo`, comes in <span style="color:#f8971d">orange</span>, <span style="color:#332a86">purple</span>, and <span style="color:#35bdb2">teal</span>.

The themes were designed by [John Balnaves][JB] for The Episcopal Church.


## Issues

### Duplicate files

Many files are duplicated within the themes:

* *29 files* are identical in all six themes;
* *one file* (`parts/shared/html-header.php`) is identical in five themes (all except `designtwo`);
* *14 files* are identical in the three `designone` themes;
* *nine files* are identical in the three `designtwo` themes;
* *three files* are identical in `designtwo` and `designtwo_purple`;
* *one file* (`parts/shared/header.php`) is identical in `designtwo_purple` and `designtwo_teal`; and
* oddly, *one file* (`img/border.png`) is identical in `designone` and `designtwo_teal`.

### Thumbnail images

Thumbnail images included in these themes are not actual screen capture images. Instead, the `screenshot.png` in each theme displays The Episcopal Church logo superimposed on a "stained glass" texture resembling the theme's header background. As a result, `designone_teal` and `designtwo_teal` provide identical `screenshot.png` files.

## Third-party theme components

### WPAlchemy

Twelve of the 29 identical files appear to be from [WPAlchemy][WPA] v1.5.2. Another six of these files (found in the `metaboxes` directories) follow the WPAlchemy filename pattern.

The [WPAlchemy framework][WPA] is available under the [MIT license][MIT]. 

[WPA]: https://github.com/farinspace/wpalchemy
[MIT]: http://en.wikipedia.org/wiki/MIT_License
[JB]: http://johnbalnaves.com/