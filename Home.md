#IDX data format
IDX is a binary format for storing structured data such as data in a 3D Cartesian grid. IDX uses HZ-order indexing, a hierarchical variant of the Lebesgue space filling curve (Z-order indexing). HZ-order data layout has three key features:
* It is hierarchical but unlike other hierarchical schemes, no there is no data "pyramid", thus no data replication.
* In each resolution, its indexing scheme has strong locality.
* Conversion from Z-order indices to HZ-order indices is very fast, requiring only a simple sequence of bit-string manipulations.

On top of the HZ-order indexing, IDX organizes data in files, each contains multiple blocks of the same size. Users control the number of files and the size of a block. This allows IDX to:
* Work with grids whose dimensions are not powers of 2.
* Support region-of-interest data writing.
* Be flexible in the way data is written and read.

Because of its features, the IDX format lends itself favorably to progressive, streaming data transfer.