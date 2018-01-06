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
* MLINE (rudimentary, but as good as it can be without extracting the MLINESTYLE from the OBJECTS section at the end of the DXF file)
* MTEXT (as good as it can be without any knowledge of text metrics)
* MULTILEADER (3D and OCS support has not been added; this entity is very complex and adding 3D/OCS support would take a long time)
* POINT (the [PDMODE feature](https://knowledge.autodesk.com/support/autocad/learn-explore/caas/CloudHelp/cloudhelp/2016/ENU/AutoCAD-Core/files/GUID-82F9BB52-D026-4D6A-ABA6-BF29641F459B-htm.html) is not implemented, but I assume the purpose of this feature is to ease drafting rather than affect the appearance of the drawing)
* POLYLINE (except polyface meshes)
* SOLID (I think it is best to ignore the FILLMODE system variable, assuming its purpose is to ease drafting)
* SPLINE
* TRACE (see SOLID)
* TEXT (although some DXF styling parameters, like upside-down text, are omitted because they cannot be stored in the [OGR style string](http://www.gdal.org/ogr_feature_style.html))

### Implemented with room for improvement

* DIMENSION: missing 3D and OCS support (affects both the anonymous block logic and the fallback renderer)
* HATCH: missing fill type support
* LEADER: missing 3D and OCS support
* LWPOLYLINE: missing support for the "width" option (does POLYLINE have this too?)

### Missing, with the potential to implement in the future

Some of these are very hard and low-priority.

* MESH (little-used)
* MPOLYGON (little-used; ostensibly similar to HATCH but actually annoyingly different)
* Polyface meshes in POLYLINE (polygonal and polyface meshes are considered [legacy](https://knowledge.autodesk.com/support/autocad/learn-explore/caas/CloudHelp/cloudhelp/2016/ENU/AutoCAD-Core/files/GUID-768D260C-DDC7-4BD7-8D1F-92E9E4A4E9EA-htm.html) in favor of MESH)
* SURFACE (little-used in a geospatial context, and extremely complex)
* TABLE (this is actually very easy - since it subclasses AcDbBlockReference it can be mapped to TranslateINSERT)
* TOLERANCE (little-used)
* WIPEOUT (would require restructure of how the DXF reader works)

### No prospect of implementing

* RAY, XLINE ("infinite" geometry, so problematic to implement in OGR)

## Other improvements

I'll try to deal with these for GDAL 2.3:

* **(done)** `RawCodeValues`, suggested by Nikolai Lebedev at [PR #225](https://github.com/OSGeo/gdal/pull/225)
* Fix PaperSpace ([Trac #7121](https://trac.osgeo.org/gdal/ticket/7121))
* Give the writer some love, with a goal to try to ensure graphically accurate round-tripping of all DXF files in the test data directory, to the best extent possible

## Known issues

Certain issues that I know about but have chosen not to fix (besides those explained above):

* The DIMENSION fallback renderer, used when the anonymous block is absent, is pretty rudimentary. I personally don't plan to work on it any further. Note that AutoCAD refuses to open DXF files that have a DIMENSION with no anonymous block.
* Text using AutoCAD-specific SHX (plotter) fonts, such as "txt", is reported as being in Arial.
* Text with a nonzero oblique angle, or that is upside down and/or backwards, will appear normal, due to the lack of support for these properties in an OGR style string. I don't think there is too much point adding these to the spec, as these attributes are little-used and not commonly available in other software.
* The writer doesn't know about transparency. This means that hidden objects, which are represented using fully transparent colors by the reader, do not round-trip correctly.
* 3DFACE entities are represented by POLYGON geometries with a PEN() style tool, a combination which the writer struggles with. It's difficult to know what the canonical representation of 3DFACE is (filled or outlined). These entities are relatively uncommon, so I don't plan to fix this.
* The writer does not write out ATTRIB entities for a POINT feature with a non-empty BlockAttributes field, that is to say, block attributes are not round-tripped. This is certainly a gap in the feature set, but I only plan to write this code if someone expresses a need for it.