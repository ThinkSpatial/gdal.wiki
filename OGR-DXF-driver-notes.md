## Entities

### Implemented well

* ARC
* CIRCLE
* ELLIPSE
* INSERT
* LINE
* POINT, although the [PDMODE feature](https://knowledge.autodesk.com/support/autocad/learn-explore/caas/CloudHelp/cloudhelp/2016/ENU/AutoCAD-Core/files/GUID-82F9BB52-D026-4D6A-ABA6-BF29641F459B-htm.html), where all points in the drawing are displayed using the same preset symbol (out of a choice of 20), is not implemented
* POLYLINE (not really familiar with this)

### Implemented with room for improvement

* 3DFACE: needs testing
* ATTDEF/ATTRIB: missing support for invisible attributes (proper support for multiline attributes is missing, but that is impossible to implement)
* DIMENSION: missing 3D and OCS support
* HATCH: needs more testing; missing fill type support
* LEADER:
    * need to test color support
    * missing 3D and OCS support
    * missing spline support
* LWPOLYLINE: missing support for the "width" option
* MLEADER:
    * missing support for multiple leader lines
    * missing support for block content
    * missing 3D and OCS support
    * missing spline support
* MTEXT: numerous fields that could be included in the OGR style string are ignored
* SOLID: FILLMODE system variable is ignored
* SPLINE: needs testing
* TEXT: missing support for mirroring, possibly other things

### Missing, with the potential to implement in the future

Some of these are very hard and low-priority.

* HELIX (**easy** - can be implemented as an alias for SPLINE)
* MESH
* MLINE
* Polyface meshes in POLYLINE
* SURFACE
* TABLE
* TOLERANCE
* TRACE (**easy** - identical to SOLID)
* WIPEOUT

### No prospect of implementing

* RAY, XLINE ("infinite" geometry, so problematic to implement in OGR)