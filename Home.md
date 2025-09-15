# Welcome to the HDF5_BLS wiki!

This wiki presents the use of the HDF5_BLS library. [HDF5](http://www.hdfgroup.org/HDF5/) is a very popular format in the scientific community, and is used by many large scientific projects. We here propose to use HDF5 to store data obtained during Brillouin Light Scattering (BLS) experiments, independently of the type of instrument used to acquire the data and the parameters used in the experiment.

To allow for a unified way of storing and reading data, we propose to add two layers of abstraction on top of HDF5:
- All the data obtained during a BLS experiment is stored under the "Brillouin" group, at the root level of the HDF5 file.
- All the elements stored in the HDF5 file have a "Brillouin_type" attribute, which is a string describing the type of the element.

The HDF5_BLS library is a Python library, which provides a set of functions to read and write data from/to HDF5 files, and manipulate the file to comply with the two layers of abstraction described above.

