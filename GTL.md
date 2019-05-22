In UCVM, geotechnical layer (GTL) refers to the near-surface region of the velocity models.  These regions have significant impact on ground motion simulations.

* CVMs with GTLs : CVM-H, CVM-S4, CVM-S4.26, CVM-4.26.M01, CCA06, CS17.3, CS17.3-H

* Description of Ely-Jordan GTL method
* [Ely Jordan Geotechnical layer](https://github.com/SCECcode/UCVMC/wiki/Geotechnical-Layer-(GTL))
* [Technical Description of Ely-Jordan method](https://elygeo.net/2016-Vs30GTL-Ely+4.html)
* How to use the GTL option in ucvm_query

## How to enable/disable GTL from models
Both CVM-S4 and CVM-S4.26.M01 have builtin GTL that can not be disabled. For other models with GTL, there are two different methods for enable and disable GTL depending on the models.

### CVM-H 
The default GTL setting for CVM-H is off and the flag can be found in installdir/conf/ucvm.conf file.

<pre>
# CVM-H model flags. The model defaults are:
# No 1D background model
# No GTL added
#
cvmh_param=USE_1D_BKG,False
cvmh_param=USE_GTL,False
#
</pre>

To enable GTL, update the last line to be,
<pre>
cvmh_param=USE_GTL,True
</pre>

### CVM-S4.26, CCA06, CS17.3, CS17.3-H
The default GTL setting for CVM-S4.26, CCA06, CS17.3 and CS17.3-H are off. The GTL setting can be set in each model's config file located at installdir/model/cvms5/data/config, installdir/model/cca/data/config, installdir/model/cs173/data/config and installdir/model/cs173h/data/config

<pre>
# GTL on or off?
gtl = off 
</pre>

To enable GTL, change the line to
<pre>
gtl = on
</pre>