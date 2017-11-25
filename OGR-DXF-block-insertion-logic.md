This is to help me remember how it works...

**Initialisation** (on data source open)
* `OGRDXFDataSource::ReadBlocksSection` (ogrdxf_blockmap.cpp): Reads in the entire blocks section as features and stores them in the data source. `InsertBlockInline` will **never** be called at this stage; when an INSERT is encountered, it will be handled by `InsertBlockReference`. We cannot rely on having any info about the referenced block yet, as it may be yet to be read in ([#7106](https://trac.osgeo.org/gdal/ticket/7106)).

**Reading of entities** (may occur zero or more times)
* Upon encountering an INSERT entity in the ENTITIES section...
  * **DXF_INLINE_BLOCKS = TRUE**: `OGRDXFLayer::InsertBlockInline`: Forms a list of all entities needing to be inserted, and transforms them according to the given transformer. Any block references are inserted recursively (`bInlineRecursively` is always true in this case) using the transformation data in the special `OGRDXFFeature` fields. 
  * **DXF_INLINE_BLOCKS = FALSE**: `OGRDXFLayer::InsertBlockReference`: Inserts a POINT feature with data relating to the block insertion parameters. At this stage, all blocks are known; but `InsertBlockReference` may be called from initialisation code where some blocks remain unknown, so it must not call `poDS->LookupBlock`.

**Blocks layer** (when DXF_INLINE_BLOCKS = FALSE only)
* `OGRDXFBlocksLayer::GetNextUnfilteredFeature`: Inserts the contents of the block using `InsertBlockInline` without recursion (`bInlineRecursively` is always false in this case) and returns them one by one.

**Dimension anonymous block/leader arrowhead**
* `OGRDXFLayer::TranslateDIMENSION` and `OGRDXFLayer::InsertArrowhead`: Insert the relevant block using `InsertBlockInline` with recursion (`bInlineRecursively` is always true in this case).