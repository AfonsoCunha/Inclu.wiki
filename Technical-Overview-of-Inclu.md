# Introduction and context

The aim of this report is to provide an overview of the Inclu application, an application designed to help visually impaired users explore public indoor spaces more effectively. The application uses artificial intelligence and machine learning algorithms to recognize and interpret the user's surroundings through their smartphone's camera, and delivers descriptive and informative audio content to the user based on their location and the data collected.

The application is intended for use by people who are blind or have visual impairments, who often face significant challenges when navigating public indoor spaces such as train stations, shopping centers, or airports.

The report will describe the architecture and functioning of the application in detail, including the design of the user interface, the use of artificial intelligence algorithms for recognition, and the processing and delivery of audio content. 

# Overall architecture

In order to fulfil the requirement of not requiring download or installation, the application is built as a web-based system using React.js, a popular JavaScript library for building user interfaces. 
The application was developed in a way to not require a backend server to function, to minimize system complexity and infrastructure costs when deploying the application. Since the application doesn't require a backend server to function, it can be deployed using a simple static hosting solution, such as AWS Amplify.

The user interface is designed to be intuitive and easy to use, with a focus on simplicity and clarity, with high-contrast elements to enable visually impaired users to access information more easily

# User interface

The user interface is designed to be intuitive and easy to use, with a focus on simplicity and clarity, with high-contrast elements to enable visually impaired users to access information more easily

The interface is designed to be intuitive and easy to use, with large buttons and clear labeling to make it easier for users to navigate through the application. The interface is also designed to be responsive, adapting to different screen sizes and orientations to ensure that the application is usable on a wide range of devices.

# Space recognition

The environment requirement algorithm used in the application assumes that an indoor building can be split into zones and that each zone can have zero or more relevant items of interest. The application then provides audio information for each zone and for each item of interest. 

The space recognition algorithm attempts to analyze video frames to understand if the user is in in a given zone and/or pointing the smartphone camera to any relevant point of interest.

The following image shows a representation of the interior of a building as seen by the algorithm:

![alt text](https://github.com/AfonsoCunha/Inclu/blob/main/Docs/Images/building-seen-by-algorithm.png?raw=true)

The items (blue boxes) represent a given point of interest that should trigger audio information.  
The zones an abstract representation of a given area that may contain several items. 
The orange squares represent areas of interest that are recognizable by the algorithm just for the purpose of identifying the zone where a user is. These areas of interest do not trigger any specific audio information but may trigger audio information for the zone.

The audio delivery logic follows two main rules:
* If a point of interest is detected, and it is the first time something in the zone the point of interest is located is detected, play the audio for that zone.
* If an item is detected, and it is not the first time something in the zone the item is located is detected, play the audio for that item.

The image recognition model is a standard image classification model. The model is capable of accurately identifying points of interest and the corresponding zones the users are located effectively (over 95% accuracy in the test set and approximately 80-90% accuracy in real-world scenario when used by untrained blind persons using the app), with high traffic areas (e.g., ticket booths, train queues) and areas with few distinguishable visual features (e.g., corridors) being the most prone for errors. False positives (detection of a zone when there is nothing to detect) is also observed to occur occasionally, which leads to incorrect audio information being provided to the user and poor user experience. False positives tend to occur more frequently when the position of the camera is leaning towards to ceiling or the ground and when the floor/ceiling has few distinguishable visual features.

# Data storage

The application does not store any data from the user. All video frames are analyzed in the user device and released from memory immediately after the analysis is complete.

The only data that is relevant for this project is the data related to the training of the image recognition models used in the application.
This data consists of thousands of images representing points of interest that are recognizable by the recognition model. 

This data is available for download [here](https://www.kaggle.com/datasets/afonsocunha/inclu).
For a given location (e.g., Cais do Sodré Transportation Terminal), each recognizable point of interest is given an Id, which is the name of the folder where the images of that point of interest are stored. This Id corresponds to the Id in the file views.json.

# Conclusion and future work

In conclusion, the developed application provides visually impaired users with a valuable solution for navigating public indoor spaces. Through the use of artificial intelligence and machine learning, the application utilizes the smartphone's camera to recognize and interpret surroundings, delivering descriptive audio content to guide users.

Future work includes expanding recognition capabilities to cover diverse indoor environments, refining algorithms for improved accuracy and reducing false positives, and possibly incorporating additional features like real-time navigation guidance and voice commands. Continuous user feedback and usability enhancements will further optimize accessibility.

In summary, this application exemplifies the potential of combining artificial intelligence, web technologies, and accessibility considerations to empower visually impaired individuals in navigating public indoor spaces. Ongoing development and user-centered design will ensure its continuous improvement and positive impact on the lives of users.