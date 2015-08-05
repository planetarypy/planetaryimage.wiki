* Python 2/3 compliant
* Simple binary read / GDAL reader via introspection
* Numpy out
* Pep8-ish
* Sphinx and NumpyDoc
* Travis-CI (2.7+)
* Tox testing  (build out test files, Austin students, ISIS tests, 2.7+)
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


## Test and Documentation Requirements
* Tests must be implemented/executed with [PyTest](http://pytest.org/latest/)
* Docstrings must be in [numpydoc format](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt)
* The packages `sphinx` and  `numpydoc` should be development dependencies (in cookiecutter template!).
* Validity of all doctests (in code or docs) must be validated by continuous integration.

Currently, the [planetaryimage package](https://github.com/planetarypy/planetaryimage) adheres to these requirements.  Look at the `numpydoc` docstrings, the docs, the tests, the `Makefile`, `tox.ini` and `.travis.yml` for examples.