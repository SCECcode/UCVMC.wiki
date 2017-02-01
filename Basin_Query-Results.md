## ucvm_query

Usage: ucvm_query [-m models] [-c coordtype] [-f config] < file.in > file.out

<pre>
Flags:
	-h This help message.
	-m Comma delimited list of crustal/GTL models to query in order
	   of preference.
	-c Z coordinate mode: geo-depth (gd, default), geo-elev (ge).
	-f Configuration file. Default is ./ucvm.conf.
	-v Display model version information only.

Input format is:
	lon lat Z(meters) (e.g. -118.00 34.00 0.0)

Output format is:
        lon lat Z elevation vs30_from_Map cvm_name cvm_vp(m/s) cvm_vs(m/s) cvm_rho(kg/m3) gtl_name gtl_vp gtl_vs gtl_rho combining_algorithm_name combined_vp combined_vs combined_rho
</pre>