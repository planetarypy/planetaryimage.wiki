* Python 2/3 compliant
* Simple binary read / GDAL reader via introspection
* Numpy out
* Pep8-ish
* Sphinx and NumpyDoc
* Travis-CI
* Tox testing  (build out test files, Austin students, ISIS tests)
* minimize external dep.
* BSD
* Model after AstroPy
* separate module for GDAL, IDL

questions:
- writer: from ISIS3 or ...? Does PDS have a writer
- support for Anaconda (best for now though)
- GDAL API or RasterIO
- compressed PDS not supported
- Austin's GDAL reader...
-Viewer? Ginga, Austin's Gui, TuiView

Why GDAL (we know painful dep.):
supported in Anaconda
compression support
transparency
color options
pyramids (support for any image)
Need to add more metadata reads...?


