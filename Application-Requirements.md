This page contains a list of the requirements for the Inclu application: 

**Application requirements**

* As a blind person, I want to use my smartphone camera to recognize my surroundings, so that I can better understand what surrounds me when I am navigating in an indoor building.

* The recognition algorithm shall be able to recognize relevant zones in indoor buildings, and provide audio feedback of where the user is pointing their phone. 

* The user shall hold their smartphone with his hand and point the smartphone back camera to the environment. 

* As a blind person, I want a clean user interface with the minimum amount of controls as possible, so that I can more easily use the app. 



**Accessibility and Compatibility requirements**

* As a blind person, I want to use a web application, so that I do not have to install a mobile application to use the application.

* As a blind person, I want to be able to use the application in iOS and Android smartphones released on or after 2021.   

* As a blind person, I want to access the application in Google Chrome in Android smartphones and Safari in iOS smartphones. 


**Environment recognition logic**

The environment requirement algorithm used in the application assumes that an indoor building can be split into zones and that each zone can have zero or more relevant points of interest, and attempts to analyze video frames to understand if the user is in in a given zone and/or pointing the phone camera to any relevant point of interest.

The following image shows a representation of the interior of a building as seen by the algorithm:

![alt text](https://github.com/AfonsoCunha/Inclu/blob/main/Docs/Images/building-seen-by-algorithm.png?raw=true)

Considering the logic described above, the application can use a classification algorithm to extract information from the video frames and understand where the user is located and to what the user is pointing. 




