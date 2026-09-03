# How to pass MIB to the Manager

17. How to make use of random MIBs at my Manager application?

18. Starting from PySNMP 4.3.x, plain-text (ASN.1) MIBs can be automatically parsed into PySNMP form by the [PySMI](http://snmplabs.com/pysmi/) tool. PySNMP will call PySMI automatically, parsed PySNMP MIB will be cached in \$HOME/.pysnmp/mibs/ (default location).

    MIB compiler could be configured to search for plain-text MIBs at multiple local and remote locations. As for remote MIB repos, you are welcome to use our collection of ASN.1 MIB files at <https://pysnmp.github.io/mibs/asn1/> as shown below.

**literalinclude:** `/../../examples/hlapi/asyncore/sync/manager/cmdgen/custom-asn1-mib-search-path.py` *(file not found)*

[Download](https://github.com/pysnmp/pysnmp/blob/main/examples/hlapi/asyncore/sync/manager/cmdgen/custom-asn1-mib-search-path.py) script.

Alternatively, you can invoke the [mibdump.py](http://snmplabs.com/pysmi/mibdump.html) (shipped with PySMI) by hand and this way compile plain-text MIB into PySNMP format. Once the compiled MIBs are stored in a directory, add the directory to your MibBuilder's MibSources.

```
builder = engine.getMibBuilder()
# Make ./mibs available to all OIDs that are created
# e.g. with "MIB-NAME-MIB::identifier"
builder.addMibSources(builder_module.DirMibSource(
    os.path.join( HERE, 'mibs')
))
```


---
_Mirrored from the repo's Sphinx docs: [`faq/pass-custom-mib-to-manager.rst`](https://github.com/pysnmp/pysnmp/blob/main/docs/source/faq/pass-custom-mib-to-manager.rst)._
