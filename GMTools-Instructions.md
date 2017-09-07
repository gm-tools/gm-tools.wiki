# Common
All the tools are designed to run in the command line, and have been tested against Java 7 under both Windows 7 and Ubuntu. Download the zip and unpack to a local directory. You should have a directory "lib" containing the library jar files, "LICENSE" and "README.txt", and the three tools: TaxiGen.jar, SnapTracks.jar and GM2KML.jar. Instructions for each are below.

For analysis and debugging purposes, each tool outputs a KML file for viewing in [Google Earth<sup>TM</sup>](http://earth.google.com) and similar applications. By default (and in the illustrations here) a white background is added to simplify viewing, but this can be disabled within Google Earth.

# TaxiGen
Takes OSM data, combines with user-specified stand coordinates, and outputs a file representing the graph of taxiways in a standard format.

To execute:
`java -jar TaxiGen.jar OSMInputFile GMOutputFile [options]`

If you run TaxiGen.jar without any parameters, a reminder of this format will be displayed. OSMInputFile and GMOutputFile are required, all other parameters are optional and specified by -parametername=value.

**OSMInputFile**: an xml file exported from [Open Street Map](htttp://www.openstreetmap.org) ([see here](http://wiki.openstreetmap.org/wiki/Export)). To generate this: in OSM, find the required airport, click "Export", and "Manually select a different area". Drag the box around the airport's perimeter, and click "Export" to save the data locally.

**GMOutputFile**: the filename to write the taxiway data to. Formatting for this file can be found at [ASAP](http://www.asap.cs.nott.ac.uk/external/atr/benchmarks/gmFormatting.shtml).

**-stands=filename.txt**: a filename containing details of stands to add to the OSM taxiways. More detail on the format for this can be found [[here|Stand file format]]

**-angles=filename.txt** : a filename to write out angles between edges

**-kml=filename.kml**: a filename to write out KML for the taxiways for use in Google Earth or similar. This is useful for debugging the conversion process: nodes are labelled with their ID in the output, type, and OpenStreetMap ID (unless they are intermediate nodes added by TaxiGen). Stand nodes are coloured blue, other nodes are coloured yellow/orange. Edges are labelled with their ID in the  output, type, internal/OSM IDs for the nodes at either end, and bearing in degrees.

**-spacing=n**: TaxiGen can divide long straight edges up into shorter segments. This specifies the number of metres between intermediate nodes on such edges (default=50); make negative to disable.

**-minDistance=n**: when adding a node to a taxiway for a stand to attach to, if a node exists within this distance, attach to that instead (default=1)

**-rw=y/n**: include runways in outputs? y/n (default = y)

**-nearest=y/n : if no 'nearest taxiway' is specified for a stand, add it to the nearest taxiway (default = n)

**-gn=y/n : add OSM gate nodes as stands, either connecting to the nearest taxiway, or the one specified in the "stands" text file (default = n)

**-bglxml=filename : if supplied, this will read stands from the specified bglxml file (ultimate goal will be to allow full parsing as alternative to OSM)

**-conn=y/n**: run a connectivity check on the taxiway graph before writing out the GM file. If it is found that the graph is disconnected, then DebugConnectivity.kml will be written out. The disconnected subgraphs are shown as separate groups of nodes, and each is numbered. TaxiGen will ask for your choice of subgraph to keep (or gives the option to quit if the OSM raw data needs fixed). Some airports in OSM have the perimeter of runways marked as runways, disconnected from the taxiway network, or stands that have not been connected properly to the taxiways. This option will pick up on these kinds of issue. (default = y)

As an example, included in the "examples" directory bundled with the tools is an extract from OpenStreetMap for Manchester Airport. Run:

    java -jar TaxiGen.jar MAN_OSMStands-with23LStartAsTaxiways.osm MAN_OSM_GM_Test.txt -stands=MANStands_osm.txt -kml=MAN_OSM_Test.kml -angles=MAN_OSM_Angles_Test.txt

to generate GM, Angles and KML files with "_Test" suffixes which should match those included in the bundle.

# SnapTracks
Takes raw flight tracks and snaps them to the taxiways specified in a ground movement ("GM") files as output by TaxiGen.

To execute:
`java -jar SnapTracks.jar GMInputFile OutputFilePrefix AirportID TrackFile1;TrackFile2;TrackFile3... [options]`

If you run SnapTracks.jar without any parameters, a reminder of this format will be displayed. GMInputFile,OutputFilePrefix,AirportID, at least one TrackFile, -alat and -alon are required, all other parameters are optional and specified by -parametername=value.

**GMInputFile** : The GM file specifying the taxiway graph as output by TaxiGen. Must contain node and edge sections, and the nodes must have lat/lon coordinates as well as x/y.

**OutputFilePrefix** : SnapTracks generates several output files (detailed below), this is used as the base name for all of them.

**AirportID** : The three letter IATA code for the airport. Used to determine inbound/outbound/other nature of flights.

**TrackFileN** : A tab-delimited text file specifying the raw aircraft movement coordinates to be snapped to the taxiways. The format is specified [[here|Tracks file format]].

**-alat=x** : latitude of airport, so distant points can be filtered out (required)

**-alon=y** : longitude of airport, so distant points can be filtered out (required)

**-start=n** : start at flight number n (default=0)

**-end=n** : end at flight number n (default=no limit)

**-noclean** : disable [[cleaning]] of tracks (default is enabled)

**-snapped** : tracks are already snapped (the snapped coordinates are output to a text file as part of the snapping process: reusing these considerably speeds up the process if it needs rerun for some reason) (default=false)

**-threads=4** : number of threads to use (default is whatever is returned by JVM for `Runtime.getRuntime().availableProcessors())`

**-step=10** : for [[transpositions]] - step width in metres (default=10)

**-steps=50** : for [[transpositions]] - number of steps out (default=50)

**-b=1800** : if there is a gap of more than this in metres between points in the raw track, split into two separate tracks (<0 to disable) (default=1800)

**-min=n** : minimum number of points in a track (after cleaning) near airport before snapping will be attempted - if less than this, the track will be discarded (default=10)

**-clean_m=0.8** : parameter for the cleaning stage: maximum fraction of points in a track that we'll try to fix (more than this and it will give up) (default=0.8)

**-clean_M=15** : parameter for the cleaning stage: maximum number of points in a track that we'll try to fix (more than this and it will give up) (default=unlimited) (this performs n choose k iterations so over 30 is very slow - an hour or two to process the track, plus at least several GB of heap needed to store the intermediate results. From experience, 15 works quite well)

**-clean_d=n** : parameter for the cleaning stage: maximum distance from airport in km (default is 10)

_Files written out_
SnapTracks writes out several files:

**Prefix_withFlights.txt** : The [GM format](http://www.asap.cs.nott.ac.uk/external/atr/benchmarks/gmFormatting.shtml) file, containing the taxiways specified in GMInputFile, plus routes and timings for the snapped aircraft movements

**Prefix_EdgeTaxiTimes.txt** : A tab-delimited text file specifying the travel times for individual edges for each aircraft

**Prefix_EdgeTimeDetails.txt** : A tab-delimited text file specifying more detail on the times for each edge

**Prefix_SnappedTracks.txt** : The flight tracks from the combined TrackFiles, with the coordinated updated to lie on the edge that they were snapped to

**Prefix_Snapped.kml** : A KML file showing the taxiways, the raw flight tracks, the displaced tracks if applicable, and the snapped route for each aircraft that was successfully snapped

# GM2KML
Takes output from TaxiGen and SnapTracks, performs aggregation as necessary, and outputs visualisations in KML, suitable for viewing in Google Earth<sup>TM</sup>. Depending on the mode, movements specified in the supplied inputGMFile can be grouped into "time bins": this allows an aggregation of movements taking place at the same time of day over the whole period.

To execute:
`java -jar GM2KML.jar inputGMFile [options]`

If you run GM2KML.jar without any parameters, a reminder of this format will be displayed. inputGMFile is required, all other parameters are optional and specified by -parametername=value.

**inputGMFile** : GM definition file as output by TaxiGen or SnapTracks. This must contain lat/lon coordinates on nodes for the rendering to work.

**-o=filename** kml output filename (default=gm2kmlOutput.kml)

**-m=mode** : one of STATIC, ALL_MOVEMENTS, ALL_MOVEMENTS_BINNED, STAND_PATHS, STAND_PATHS_BINNED, VISITS_PER_STAND, MOVEMENTS_PER_EDGE, AVERAGE_SPEED_PER_EDGE, AVERAGE_SPEED_PER_EDGE_BINNED (details on the modes are [[here|GM2KML Modes]]) (default=STATIC)

**-d=filename** : specifies filename into which to write details of the processed movements

**-t=filename** : specifies filename from which to read edge times, the "_EdgeTaxiTimes.txt" as output by  SnapTracks (required for speed related modes)

**-bins=30,120,180** : overrides binterval; specifies time bins for the "binned" modes. Comma-separated, number of minutes from midnight for the start of each bin (one is automatically added from midnight to the first specified one). Example defines bins for 0000-0030,0030-0200,0200-0230 and 0230-0000 

**-bweekend=y/n** : separate time bins will be created for weekends and weekdays (default=n)

**-binterval=480** : generate time bins of the specified length in minutes (example here will make bins for 0000-0800,0800-1600,1600-0000) (default=180 / 3hours)

**-iso=n** : for speed related modes, ignore speeds over the specified value in m/s (used to erroneous values caused by noise in the data) (default is no limit, but 40m/s is suggested)