This page contains a list of the requirements for the Inclu application: 

# Application requirements

_As a blind person, I want to use my smartphone camera to recognize my surroundings, so that I can better understand what surrounds me when I am navigating in an indoor building._

**Acceptance criteria:** 

* The user holds their smartphone with his hand and points the smartphone rear camera to the environment to initiate the recognition.
* The recognition algorithm is able to recognise relevant zones in indoor buildings, and provide audio feedback of where the user is pointing their phone. 
* The recognition algorithm should be fast enough to enable a good user experience, with a recognition time lower than 1 second. 


# Accessibility and Compatibility requirements

_As a blind person, I want to use a web application, so that I do not have to install a mobile application to use the application._

**Acceptance criteria:** 

* The application is a web application. 
* The application can be used with iOS and Android smartphones released on or after 2021.   
* The application can be used with Google Chrome in Android smartphones and Safari in iOS smartphones. Extending compatibility to other browsers is positive but not absolutely required. 
* The application requires a connection to the internet to work. Extending access to offline operation is positive but not absolutely required. 

# Environment recognition logic 

The environment requirement algorithm used in the application assumes that an indoor building can be split into zones and that each zone can have zero or more relevant points of interest, and attempts to analyze video frames to understand if the user is in in a given zone and/or pointing the smartphone camera to any relevant point of interest.

The following image shows a representation of the interior of a building as seen by the algorithm:

![alt text](https://github.com/AfonsoCunha/Inclu/blob/main/Docs/Images/building-seen-by-algorithm.png?raw=true)

Considering the logic described above, the application can use a classification algorithm to extract information from the video frames and understand where the user is located and to what the user is pointing.

Potencial limitations:
* Areas with distinguishable visual features may be difficult to recognise (e.g., it may be difficult to distinguish two white and identical corridors) 
* Large camera obstructions may significantly reduce recognition accuracy 


# User Interface (UI) requirements 

_As a blind person, I want a clean user interface with the minimum amount of controls as possible, so that I can more easily use the app._

**Acceptance criteria:**
* The application makes use of device sensors to attempt to infer informations needed for the operation without explicitly requesting the user to input information whenever possible. E.g., the application attempts to obtain the user GPS location to avoid asking the user to type his location. 
* Whenever access to a sensor which is absolutely necessary for the operation of the application (e.g., camera), the application displays an error informing the user about the situation.
* The user interface follows WCAG 2.1 guidelines for level AA. Given the unconventional nature of this application, some deviations to this standard are allowed, but UX tests need to be performed with the target users of the application.
* The language of user interface is Portuguese. 

**Mockups:**

<img width="1098" alt="Screenshot 2023-03-14 at 21 41 54" src="https://user-images.githubusercontent.com/57078381/225146318-c492ce8a-7e5f-4050-82e8-bf4c7698475a.png">






