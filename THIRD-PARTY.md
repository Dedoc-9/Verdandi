<!-- SPDX-License-Identifier: AGPL-3.0-only -->
# Other authors' code in this repository

Nine fdlibm 5.3 source files are copied into `mathkernel/ORACLE/src/` (Copyright Sun Microsystems, Inc.); each keeps its
notice. The graybox holds fdlibm 5.3's sine, cosine and atan2 written again in JavaScript (`graybox/web/sim.js`) and in
Python (`graybox/rules_ref.py`), nearly statement by statement, with fdlibm's constants and FreeBSD's later correction
to atan2; Sun's notice for them stands at the end of this file. The game's state depends on them.

Some files contain short functions that others published, and do not name their authors. The first four draw the
picture; the last finds the shape under the mouse in the editor. The simulation uses none of them.

- `hash12` (in `art/web/scene_render.js`; `h12` in `graybox/web/render.js`) is David Hoskins's, from
  the tab "Common" of the page "Hash without Sine", 2014 (<https://www.shadertoy.com/view/4djSRW>), under the MIT
  licence. The page's tab for sound has another licence (CC BY-NC-SA 3.0); nothing here comes from it;
- the noise in the same two files (`noise`, `vnoise`) is the function `noise` of Inigo Quilez's page "Noise - value -
  2D", 2013 (<https://www.shadertoy.com/view/lsf3WH>), in its cubic form and with another hash, under the MIT licence;
- the tone curve (`aces` and `tonemap` in the same two files, and one line of the page that `art/preview.py`
  writes) is the fit that Krzysztof Narkowicz published on 2016-01-06
  (<https://knarkowicz.wordpress.com/2016/01/06/aces-filmic-tone-mapping-curve/>) and offers under CC0 or the MIT
  licence;
- the inverse of a 4 x 4 matrix (`invert` in `art/web/scene_render.js`) is the function `__gluInvertMatrixd`
  of the file `project.c` in SGI's OpenGL Utility Library, where a comment names David Moore as its contributor, under
  the SGI Free Software License B, version 2.0;
- the test whether a point lies in a polygon (`insidePoly` in `art/web/play.js`) is W. Randolph Franklin's
  `pnpoly` (<https://wrfranklin.org/Research/Short_Notes/pnpoly.html>), under a licence with MIT's permission and
  disclaimer and three conditions of its own.

The notices stand at the end of this file; CC0 asks for none. Each function was compared with its published text on
2026-12-25: the curve at its author's page; the hash and the noise with public copies of their pages, the hash also with
the page itself; the inverse and the polygon test with public copies of the C code. The steps and the numbers are the
same in every copy, with three exceptions: `tonemap` also cuts negative values to 0 before the curve and applies a gamma
of 2.2 after it, the noise leaves out a sum with zero, and the inverse leaves out the test for a determinant of zero. A
search for known constants, names and texts found these functions; it does not show that there are no others.

## Notices

`hash12`, in `art/web/scene_render.js` and, as `h12`, in `graybox/web/render.js`:

Copyright (c)2014 David Hoskins.

The noise in the same two files:

Copyright © 2013 Inigo Quilez

Both are under the MIT licence, with the same words:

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

`invert`, in `art/web/scene_render.js`, from SGI's OpenGL Utility Library:

Copyright (C) 1991-2000 Silicon Graphics, Inc. All Rights Reserved.

Its licence, the SGI Free Software License B, version 2.0, of 2008-09-18, lets a reference stand for the permission
notice: <http://oss.sgi.com/projects/FreeB/>.

`insidePoly`, in `art/web/play.js`, from `pnpoly`:

Copyright (c) 1970-2003, Wm. Randolph Franklin

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of
the Software, and to permit persons to whom the Software is furnished to do so,
subject to the following conditions:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimers.
2. Redistributions in binary form must reproduce the above copyright notice in
   the documentation and/or other materials provided with the distribution.
3. The name of W. Randolph Franklin may not be used to endorse or promote
   products derived from this Software without specific prior written
   permission.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

fdlibm's sine, cosine and atan2, in `graybox/web/sim.js` and `graybox/rules_ref.py`:

Copyright (C) 1993 by Sun Microsystems, Inc. All rights reserved.

Developed at SunSoft, a Sun Microsystems, Inc. business.
Permission to use, copy, modify, and distribute this
software is freely granted, provided that this notice
is preserved.
