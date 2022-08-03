**List of common functions.**

These common wall creation functions allow for `cWall` to be overridden without concequence. These functions also have a new separate thickness parameter.


* `cWall(mSide, mThickness)`  
  Creates a wall on side `<mSide>` with thickness `<mThickness>` (defaults to `THICKNESS` if not specified).

* `oWall(mSide, mThickness, ...)`  
  Similar to `cWall` but creates the wall on the opposite side of `<mSide>`.

* `rWall(mSide, mThickness, ...)`  
  Union of `cWall` and `oWall`.

* `cWallEx(mSide, mExtra, mThickness, ...)`  
  Creates a wall on side `<mSide>` with thickness `<mThickness>` (defaults to `THICKNESS` if not specified) with `<mExtra>` adjacent walls. The sign of `<mExtra>` determines which direction the extra walls extend.

* `oWallEx(mSide, mExtra, mThickness, ...)`  
  Similar to `cWallEx` but creates the walls on the opposite side of `<mSide>`.

* `rWallEx(mSide, mExtra, mThickness, ...)`  
  Union of `cWallEx` and `oWallEx`.
  
* `cBarrageN(mSide, mNeighbors, mThickness, ...)`  
  Spawns a barrage of walls with a free `<mSide>` plus `<mNeighbors>` with thickness `<mThickness>` (defaults to `THICKNESS` if not specified).

* `cBarrage(mSide, mThickness, ...)`  
  Spawns a barrage of walls with a single free `<mSide>` with thickness `<mThickness>` (defaults to `THICKNESS` if not specified).

* `cBarrageOnlyN(mSide, mNeighbors, mThickness, ...)`  
  Spawns a barrage of walls with only free `<mNeighbors>` with thickness `<mThickness>` (defaults to `THICKNESS` if not specified).

* `cAltBarrage(mSide, mStep, mThickness, ...)`  
  Spawns a barrage of alternating walls with thickness `<mThickness>` (defaults to `THICKNESS` if not specified).