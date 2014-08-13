OpenStreetMap will often have a complete mapping of all taxiways including stands at airports. Occasionally an airport will have stands mapped, but labelled as taxiways rather than "gate" or "parking_position" elements. In this latter case, TaxiGen needs to be told how to find the stands so they can be labelled correctly in the output.

More common than either of the above scenarios is that the taxiways will be mapped, but not the stands. TaxiGen will take a list of stands with their lat/lon coordinates and the taxiway that each stand is attached to. An edge is then projected at 90 degrees from the taxiway to the stand.

The stand file will specify any stands that are not present in OSM. It is a tab-delimited text file; the first line is a header for human use, so can actually contain anything. An example is below:

	Stand	Lat	Lon	Terminal	Taxiway	NodeToAttachTo
	11	532132.23N 0021627.49W	T1	JE
	12	532129.34N 0021629.45W	T1	D	N25255920
	60L	53.35885 -2.27995	WA	D	N25255918
	60	53.35897 -2.28007	WA	D
	64	532139.61N 0021653.12W	WA	D	TS-D-S-64R
	70L

The "stand" column is the only mandatory column if specifying a name for a stand which is present in OSM but is labelled as a taxiway rather than a stand (70L in the example above).

If specifying stands that are not present at all in OSM, the "Lat", "Lon" and "Taxiway" columns are compulsory. Terminal is optional but if blank, two tabs should still separate the Lon and Taxiway values to indicate the missing column. NodeToAttachTo is also optional.

**Stand** specifies the stand name

**Lat** specifies the latitude of the stand, at the point where the aircraft's nose wheel stops. This can be in either deg/min/sec or decimal format as show above.

**Lon** specifies the longitude of the stand, at the point where the aircraft's nose wheel stops. This can be in either deg/min/sec or decimal format as show above.

**Terminal** specifies the terminal that a stand is associated with. For information purposes only currently.

**Taxiway** specifies the taxiway that the stand is attached to. This must precisely match the "ref" associated with the taxiway in OSM.

**NodeToAttachTo** is the ID of a node on the taxiway graph that the stand should be attached to. This can either be an OSM node ID (prefixed with N - examples are 12 and 60L above), or a node added by TaxiGen (IDs for these can be viewed by specifying the -kml option, and opening the KML in Google Earth)