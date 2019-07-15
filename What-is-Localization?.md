# Localization

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ___Localization (noun)__: the process of determining an object’s position in 3D space._ 

The core of what we provide is for camera-embedded devices like smartphones, AR glasses, and even drones to use computer vision and AI to determine their location and orientation in the world, otherwise known as “localization” in AR speak. This is the very first step of any AR experience because unlike in VR, where the app always knows where the user is in the virtual environment, every time an AR launches, it has no idea where the user is in the real world. 

Today the most common way for apps to determine your location is through GPS which relies on satellites talking to the receiver chip in your phone. For the most part this system works brilliantly and has brought us many essential apps from booking your Uber to finding your lunch over Yelp. However, when it comes to AR, GPS isn’t nearly accurate enough to overlay digital information across the real world, often putting you tens if not hundreds of meters from your true position in dense urban environments where the satellites can’t get good reads.

To determine the camera's orientation, the common way is to rely on the phone’s IMU sensors, which are sensitive to external environmental factors, thereby resulting in insufficient accuracy. All together, this renders the current smartphone setup ill suited for AR and you end up getting stuff like this:

![alt text](https://s3-us-west-1.amazonaws.com/sturfee-public-share/Documentation/Images/What+is+localization/Yelp+AR.png)

 _Yelp’s hidden AR mode. It’s hidden for good reason and representing all the keys that can go wrong when you don’t do localization correctly._

Sturfee’s VPS solves the localization problem by letting our smartphones and camera devices “see” the world to determine its location and provide real time 3D measurements of its surroundings. VPS is like a visual GPS, but rather than a chip that receives satellite data, it’s an AI service that uses visual data inputs to let cameras provide accurate positioning and contextual information. 

Once the app knows precisely where you are and which direction you’re facing, it can start showing you information in their rightful place in the world. _And that, dear AR pioneer, is where your creativity comes in to develop apps that will change the way we have fun, discover things, and consume information through this new medium._ 

  
  
