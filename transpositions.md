The snapping process will fail if a minimum number of coordinates in the track could not be snapped to taxiways. Occasionally this occurs because there is a bias in all the coordinates of the track (perhaps due to a misconfiguration of the ADS-B equipment). SnapTracks will try transposing all the coordinates of the track by an increasing distance from the original raw data until the snapping process is successful, up to a pre-defined limit. The pattern used for the transpositions is illustrated.

![Transpositions](https://dl.dropboxusercontent.com/u/18361224/Airport_GM_Tools_Wiki/Transposition.png)

This is controlled via two parameters: the distance moved out from the original point on each iteration, and the number of steps out before terminating.