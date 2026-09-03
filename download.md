# Download PySNMP

The PySNMP software is provided under terms and conditions of BSD-style license, and can be freely downloaded from [PyPI](http://pypi.python.org/pypi/pysnmp/) or GitHub ([master branch](https://github.com/etingof/pysnmp/archive/master.zip)).

Besides official releases, it's advisable to try the cutting-edge development code that could be taken from PySNMP [source code repository](https://github.com/etingof/pysnmp). It may be less stable in regards to general operation and changes to public interfaces, but it's first to contain fixes to recently discovered bugs.

The best way to obtain PySNMP and dependencies is to run:

``` bash
$ pip install pysnmp
```

or

``` bash
$ easy_install pysnmp
```

In case you do not have the easy_install command on your system but still would like to use the on-line package installation method, please install [setuptools](http://pypi.python.org/pypi/setuptools) package by downloading and running [ez_setup.pz](https://bootstrap.pypa.io/ez_setup.py) bootstrap:

``` bash
# wget https://bootstrap.pypa.io/ez_setup.py
# python ez_setup.py
```

In case you are installing PySNMP on an off-line system, the following packages need to be downloaded and installed for PySNMP to become operational:

- [PyASN1](https://pypi.python.org/pypi/pyasn1), used for handling ASN.1 objects
- [PySNMP](https://pypi.python.org/pypi/pysnmp/), SNMP engine implementation

Optional, but recommended:

- [PyCryptodomex](https://pypi.python.org/pypi/pycryptodomex/), used by SNMPv3 crypto features
- [PySMI](https://pypi.python.org/pypi/pysmi/) for automatic MIB download and compilation. That helps visualizing more SNMP objects
- [Ply](https://pypi.python.org/pypi/ply/), parser generator required by PySMI

The installation procedure for all the above packages is as follows (on UNIX-based systems):

``` bash
$ tar zxf package-X.X.X.tar.gz 
$ cd package-X.X.X 
# python setup.py install 
# cd .. 
# rm -rf package-X.X.X
```

In case of any issues, please open a [GitHub issue](https://github.com/etingof/pysnmp/issues/new) so we could try to help out.


---
_Mirrored from the repo's Sphinx docs: [`download.rst`](https://github.com/pysnmp/pysnmp/blob/main/docs/source/download.rst)._
