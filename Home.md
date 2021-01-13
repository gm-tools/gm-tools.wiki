GM Tools are a collection of tools for generating and processing freely-available datasets for the airport Ground Movement problem.

* _TaxiGen_ reads taxiway and runway information from OpenStreetMap data, can automatically add edges connecting stands to the existing taxiways, and writes out in the format used by the ASAP group [ground movement benchmarks](http://www.asap.cs.nott.ac.uk/external/atr/benchmarks/index.shtml)
* _SnapTracks_ reads raw GPS coordinate tracks with timings and snaps them to a set of taxiways as produced by TaxiGen
* _GM2KML_ generates a number of helpful visualisations and data summaries of the output from TaxiGen and SnapTracks.

## Downloading the tools
All three tools and the required libraries can be obtained [here](https://github.com/gm-tools/gm-tools/releases/download/v1.01/1.01.zip). Detailed instructions for the use of each tool can be found [[here|GMTools Instructions]].

## Citing the tools in your work
A technical report describing the algorithms underlying these tools can be found [here](http://hdl.handle.net/1893/30962). Please cite as Brownlee, A. E. I., Atkin, J. A., Woodward, J. R., Burke, E. K. (2020) Methods And Sources For Underpinning Airport Ground Movement Decision Support Systems. Technical Report. University of Stirling. http://hdl.handle.net/1893/30962

An overview can be found in a presentation delivered at the [PATAT 2014 conference](http://www.patatconference.org/patat2014). Available are the [extended abstract](http://www.cs.stir.ac.uk/~sbr/files/Brownlee_patat2014.pdf) and [slides](http://www.cs.stir.ac.uk/~sbr/files/Brownlee_patat2014_presentation.pdf). Please cite as A.E.I. Brownlee, J.A.D. Atkin, J.R. Woodward, U. Benlic, E.K. Burke. (2014) _Airport Ground Movement: Real World Data Sets and Approaches to Handling Uncertainty_. In: Proceedings of the 10th International Conference on Practice and Theory of Automated Timetabling (PATAT 2014) pp. 462-464. For more information, please contact [Sandy Brownlee](http://www.cs.stir.ac.uk/~sbr).

## Examples
Some example benchmarks generated using this code can also be found [here](https://github.com/gm-tools/gm-tools/tree/master/benchmarks).

##Required libraries
The tools require use of several external libraries. More information about each of these can be found via the provided links:
* _JavaAPIForKML 2.2.0_ [Hompage](http://labs.micromata.de/projects/jak.html)
* _JCoord 1.0_ [Homepage](http://www.jstott.me.uk/jcoord/)
* _JGraphT 0.8.3_ [Homepage](http://jgrapht.org/)
* _Osmosis 0.43.1_ (for OSM parsing) [Homepage](http://wiki.openstreetmap.org/wiki/Osmosis)
* _JAXB 2.2.7_ [Homepage](https://jaxb.java.net/)

For simplicity, these have been bundled into a single zip archive with the GM Tools available above. Licensing information for each library is included within this archive.
