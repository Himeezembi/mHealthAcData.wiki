Introduction:

- Accelerometers are sensors for measuring acceleration forces.

Just two quick ideas:

* I wasn't able to find anything good on reconstructing shapes from accelerometer data either (just stuff that does not really seem applicable, such as reconstructing shapes from a cloth with several accelerometers in it). However, there is a lot of stuff on reconstructing shapes from point clouds. So we just need to get from accelerometer data to a point cloud ;) This is being done on a much lower resolution in dead-reckoning/inertial tracking. Maybe this could be a starting point to get a (rough) point cloud from accelerometer data, and then the method could be further refined to increase the resolution?

* I think that an efficient visualization of the created point clouds would be useful (or rather: I guess you'd need to create some data by "scanning" a few simple shapes with the phone at different movement speeds/directions, and then you could try different reconstruction algorithms to get from that data to point clouds). Just seeing the point clouds should provide a good idea concerning how well reconstructing a shape from those points might work. Maybe a simple unity script, perhaps based on something like this: https://github.com/keijiro/Pcx could be a good starting point? 