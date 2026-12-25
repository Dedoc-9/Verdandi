<!-- SPDX-License-Identifier: AGPL-3.0-only -->
# Other authors' code in this repository

Two WebGL files, `graybox/web/render.js` and `art/web/scene_render.js`, contain two short published shader functions.
Both only shade the picture; the game's state never depends on them.

- `hash12` (`h12` in the first file) is David Hoskins's, from the tab "Common" of the page "Hash without Sine", 2014
  (<https://www.shadertoy.com/view/4djSRW>), under the MIT licence; its notice stands below. The page's tab for sound
  has another licence (CC BY-NC-SA 3.0); nothing here comes from it.
- The tone curve (`tonemap` in the first file, `aces` in the second) is the fit that Krzysztof Narkowicz published on
  2016-01-06 (<https://knarkowicz.wordpress.com/2016/01/06/aces-filmic-tone-mapping-curve/>) and offers under CC0 or
  the MIT licence.

Both were compared with their published text on 2026-12-25: the steps and the numbers are the same in every copy.

## Notice for `hash12`

Copyright (c)2014 David Hoskins.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
