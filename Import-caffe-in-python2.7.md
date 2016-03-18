Welcome to the cycle3cvd-team3 wiki!

Solutions to some errors when importing caffe:

1. When using anaconda python2.7 to import caffe, sometimes the errors related to conflicts between the system python and anaconda python can be solved by

a. export PATH=/path/to/python/bin:$PATH

b. export PYTHONPATH=/path/to/caffe/python:$PYTHONPATH

c. cd path/to/caffe/python/caffe

   install_name_tool -change libpython2.7.dylib /path/to/python/lib/libpython2.7.dylib _caffe.so

2. Till now, there seems no practical way to import caffe to python3.

3. Sometimes we have to install more modules if import caffe fails. If the packages installed by "brew install" doesn't work, uninstall it and reinstall with "pip install". The packages will be installed to the same directory.

--Chenlu
