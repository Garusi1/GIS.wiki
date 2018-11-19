[gis diagram](https://photos.app.goo.gl/YtGPUYGRE4qyffQr8)# 
Welcome to the GIS wiki!

In this article I will explain you about My GIS.

Point3d:

This class includs alot of function related to points in the space (3d), and created by Boaz BM.
For example: distans between two points, up-angel, azimuth...

I add two Functions to this class:

1. MER2Geo- meter to GEO - or Cartesian to polar
input: Point3d with coords by meter format.
output: Point3d with converted coords from meter to geo.

2. Geo2MER- GEO to METER - or polar to Cartesian. 
input: Point3d with coords by geo format.
output: new Point3d with converted coords from geo to meter.

I find those fuctions very heipful for Java developers who uses GIS tools.

coords converter:

3. add - adding 3d (metric) vector (point3d type) to geo type coord.
input:  point3d geo type coord (gps), point3d metric vector.
output: new Point3d which added to it the vector values.

4. vectors3d - computes the 3D vector (in meters) between two gps like points.

5. azimuth_elevation_dist - computes the polar representation of the 3D vector be gps0-->gps1

6. isValid_GPS_Point -  return true iff this point is a valid lat, lon , lat coordinate: [-180,+180],[-90,+90],[-450, +inf]



