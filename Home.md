Introduction:

- Accelerometers are sensors for measuring acceleration forces.

Just two quick ideas:

* I wasn't able to find anything good on reconstructing shapes from accelerometer data either (just stuff that does not really seem applicable, such as reconstructing shapes from a cloth with several accelerometers in it). However, there is a lot of stuff on reconstructing shapes from point clouds. So we just need to get from accelerometer data to a point cloud ;) This is being done on a much lower resolution in dead-reckoning/inertial tracking. Maybe this could be a starting point to get a (rough) point cloud from accelerometer data, and then the method could be further refined to increase the resolution?

* I think that an efficient visualization of the created point clouds would be useful (or rather: I guess you'd need to create some data by "scanning" a few simple shapes with the phone at different movement speeds/directions, and then you could try different reconstruction algorithms to get from that data to point clouds). Just seeing the point clouds should provide a good idea concerning how well reconstructing a shape from those points might work. Maybe a simple unity script, perhaps based on something like this: https://github.com/keijiro/Pcx could be a good starting point? 
However, I guess that we have agreed on the most important things. Going forward, I think that we should go with Himee's suggestion for the next TODOs:
* Github repos for the client (get the data) and server (process/visualize the data) side components
* Some form of PM/documentation system (we can use gdocs, however I'd suggest also looking into github project boards/issues/wikis to have everything in one place and optimized for working with code - but it's you who will be working with it day to day, so that decision is up to you)

Then, Himee and I will stay in touch concerning the visual sensor data (@Himee: Should we already start weekly "Jour Fixes" to talk about the progress there on a regular basis, or should we wait for Nora? I think this strongly depends on your workload in the project with Katharina), and Nora will join us in November for the 3d shape reconstruction.

Is that OK for everyone?
1. Collect Sensor Data on an iPhone or Android Device Using MATLAB Mobile

I am not sure I understand the advantage - what would be the use of MATLAB Mobile over something like a minimal app for accessing the sensors (writing that code would eventually become necessary anyways when it comes to developing an actual proof of concept to give out to patients) and until then using an app such as:

https://play.google.com/store/apps/details?id=com.phonepi

https://play.google.com/store/apps/details?id=com.mscino.sensornode&hl=en

or reading the sensors via adb as described here:

https://stackoverflow.com/questions/33525142/recycling-sensors-from-a-broken-android-device-using-adb

2. Develop an app that collect + gets accelerometer sensor data + images taken as per movement by the phone
    - Camera calibration from a single image of a structured scene.

You mean for automatically figuring out the distance between the flash and the camera? That sounds like a very good idea!

- 3D reconstruction
   - We can look at how we can use the x, y z coordinates dataset we collected from the mobile phone to reconstructs 3D model using some of the already methods available
     - https://www.rocscience.com/help/rs3/Theory/Surface_Reconstruction.htm

Very nice overview of methods! However, these start with actual points. The initial challenge will be to get the points themselves from the accelerometer data, which probably will require a few constraints (such as maybe crossing the same point a few times with the phone and pressing a button every time that happens? I don't know, but I suspect other people have already looked into that - and if not, then this would be the first publication ;) ).


