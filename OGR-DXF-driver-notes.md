## Entities

### Implemented well

* ARC
* ATTDEF/ATTRIB
* CIRCLE
* ELLIPSE
* LINE
* MTEXT (as good as it can be without any knowledge of text metrics)
* POINT, although the [PDMODE feature](https://knowledge.autodesk.com/support/autocad/learn-explore/caas/CloudHelp/cloudhelp/2016/ENU/AutoCAD-Core/files/GUID-82F9BB52-D026-4D6A-ABA6-BF29641F459B-htm.html), where all points in the drawing are displayed using the same preset symbol (out of a choice of 20), is not implemented
* POLYLINE (not really familiar with this)
* TEXT, although some DXF styling parameters, like upside-down text, are omitted because they cannot be stored in the [OGR style string](http://www.gdal.org/ogr_feature_style.html)

### Implemented with room for improvement

* 3DFACE: needs testing
* DIMENSION: missing 3D and OCS support (affects both the anonymous block logic and the fallback renderer)
* HATCH:
    * missing spline support
    * missing fill type support
* INSERT: missing support for block base points
* LEADER:
    * need to test color support
    * missing 3D and OCS support
    * missing spline support
    * missing DIMBREAK support
* LWPOLYLINE: missing support for the "width" option
* MLEADER:
    * missing 3D and OCS support
    * missing spline support
    * missing DIMBREAK support
* SOLID: FILLMODE system variable is ignored
* SPLINE: missing support for fit points and start/end tangents (these features are both needed before LEADER/MLEADER splines can be implemented)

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