## Entities

### Implemented well

* 3DFACE (there seems to be some ambivalence as to whether these should be represented as filled polygons, as we currently do, or unfilled linestrings)
* ARC
* ATTDEF/ATTRIB
* CIRCLE
* ELLIPSE
* HELIX (read as SPLINE)
* INSERT
* LINE
* MLINE (rudimentary, but as good as it can be without reading the OBJECTS section at the end of the DXF file)
* MTEXT (as good as it can be without any knowledge of text metrics)
* POINT, although the [PDMODE feature](https://knowledge.autodesk.com/support/autocad/learn-explore/caas/CloudHelp/cloudhelp/2016/ENU/AutoCAD-Core/files/GUID-82F9BB52-D026-4D6A-ABA6-BF29641F459B-htm.html), where all points in the drawing are displayed using the same preset symbol (out of a choice of 20), is not implemented
* POLYLINE (not really familiar with this)
* SOLID (I think it is best to ignore the FILLMODE system variable, assuming its purpose is to ease drafting rather than affect the appearance of the drawing)
* SPLINE
* TRACE (see SOLID)
* TEXT, although some DXF styling parameters, like upside-down text, are omitted because they cannot be stored in the [OGR style string](http://www.gdal.org/ogr_feature_style.html)

### Implemented with room for improvement

* DIMENSION: missing 3D and OCS support (affects both the anonymous block logic and the fallback renderer)
* HATCH: missing fill type support
* LEADER: missing 3D and OCS support
* LWPOLYLINE: missing support for the "width" option
* MLEADER:
    * missing 3D and OCS support
    * missing DIMBREAK support

### Missing, with the potential to implement in the future

Some of these are very hard and low-priority.

* MESH
* MPOLYGON
* Polyface meshes in POLYLINE
* SURFACE
* TABLE
* TOLERANCE
* WIPEOUT

### No prospect of implementing

* RAY, XLINE ("infinite" geometry, so problematic to implement in OGR)