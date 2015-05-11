#IDX data format
IDX is a binary format for storing structured data such as data in a 3D Cartesian grid. A primary use of the format is to store data produced by large-scale scientific simulations, as IDX is I/O friendly and is efficient for multi-resolution data analysis and visualization. Often times different types of data analysis require the same data to be organized in different data structures to be efficient. This quickly becomes a bottleneck when the data size increases to hundreds of gigabytes or terabytes. IDX is designed to be a common format that best facilitates streaming, progressive, multi-resolution data analysis tasks, while at the same time performs decently at other kinds of data analysis. It can also be thought of not as a full-blown data structure but rather a thin wrapper around raw data, which means any more sophisticated data structure can be as easily built on top of IDX as it is for raw data.

## Indexing
A high-dimensional grid consists of samples (or cells), each assigned a high-dimensional index. To convert these indices to 1D indices, IDX uses HZ-order indexing, a hierarchical variant of the Lebesgue space filling curve (also called Z-order indexing). HZ-order data layout has three key properties:
* It is hierarchical but unlike other hierarchical schemes, there is no data "pyramid", thus no data replication. IDX simply assigns a resolution level to each sample (or cell) and rearranges the samples according to their levels.
* In each resolution, its indexing scheme has strong locality, which means samples that are close in spatial domain are also close in HZ domain. This is a property of the Z-order indexing scheme.
* Conversion from Z-order indices to HZ-order indices is very fast, requiring only a simple sequence of bit-string manipulations.

## Binary structure
On top of the HZ-order indexing, IDX organizes data in files, each contains multiple blocks of the same size. Data is always read and write at block level. The number of files per domain and the size of a block are user-defined parameters. This allows IDX to:
* Work with grids whose dimensions are not powers of 2.
* Support region-of-interest data writing.
* Be flexible in the way data is written and read. This is important since different machine architectures have different I/O characteristics.

#PIDX library
PIDX is an opensource C++ library for efficient parallel read/write of IDX files. It can be used as a drop-in replacement for other I/O libraries such as Parallel HDF5 or Parallel netCDF. PIDX has been demonstrated to out-perform some of the more popular I/O libraries and to scale to supercomputer systems with hundred thousands of cores.

TODO: cite PIDX papers