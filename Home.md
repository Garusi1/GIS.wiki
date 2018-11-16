[gis diagram](https://photos.app.goo.gl/YtGPUYGRE4qyffQr8)# 
Welcome to the GIS wiki!

In this article I will explain you about My GIS.

![](https://photos.app.goo.gl/YtGPUYGRE4qyffQr8)

coords converter:

1. UTM2Geo- UTM to GEO - or Cartesian to Radian. This class based on https://stackoverflow.com/questions/176137/java-convert-lat-lon-to-utm  with small changes, as adding also coordinat z convertion.
input: Point3d with coords by utm format.
output: Point3d with converted coords from utm to geo.

2. Geo2UTM- GEO to UTM - or Radian to Cartesian. This class based on https://stackoverflow.com/questions/176137/java-convert-lat-lon-to-utm.  with small changes, as adding also coordinat z convertion. 
input: Point3d with coords by geo format.
output: new Point3d with converted coords from geo to utm.

3. add - adding 3d (metric) vector (point3d type) to geo type coord.
input:  point3d geo type coord (gps), point3d metric vector.
output: new Point3d which added to it the vector values.

4. vectors3d - computes the 3D vector (in meters) between two gps like points.

5. azimuth_elevation_dist - computes the polar representation of the 3D vector be gps0-->gps1

6. isValid_GPS_Point -  return true iff this point is a valid lat, lon , lat coordinate: [-180,+180],[-90,+90],[-450, +inf]



