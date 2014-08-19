GM Tools are a collection of tools for generating and processing freely-available datasets for the airport Ground Movement problem. A paper describing the algorithms underlying these tools can be found here [DOI / preprint link]

* _TaxiGen_ reads taxiway and runway information from OpenStreetMap data, can automatically add edges connecting stands to the existing taxiways, and writes out in the format used by the ASAP group [ground movement benchmarks](http://www.asap.cs.nott.ac.uk/external/atr/benchmarks/index.shtml)
* _SnapTracks_ reads raw GPS coordinate tracks with timings and snaps them to a set of taxiways as produced by TaxiGen
* _GM2KML_ generates a number of helpful visualisations and data summaries of the output from TaxiGen and SnapTracks.

All three tools and the required libraries can be obtained [here](https://github.com/gm-tools/gm-tools/releases/download/v1.0-alpha.2/1alpha2.zip). Detailed instructions for the used of each tool can be found [[here|GMTools Instructions]]. Demos of the tools can be found here.

Some example benchmarks generated using this code can also be found [here](https://github.com/gm-tools/gm-tools/tree/master/benchmarks).

#Required libraries
The tools require use of several external libraries. More information about each of these can be found via the provided links:
* _JavaAPIForKML 2.2.0_ [Hompage](http://labs.micromata.de/projects/jak.html)
* _JCoord 1.0_ [Homepage](http://www.jstott.me.uk/jcoord/)
* _JGraphT 0.8.3_ [Homepage](http://jgrapht.org/)
* _Osmosis 0.43.1_ (for OSM parsing) [Homepage](http://wiki.openstreetmap.org/wiki/Osmosis)
* _JAXB 2.2.7_ [Homepage](https://jaxb.java.net/)

For simplicity, these have been bundled into a single zip archive with the GM Tools available above. Licensing information for each library is included within this archive.
