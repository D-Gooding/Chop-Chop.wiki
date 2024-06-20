This document will be a quick summary about the technologies used throughout the project, how the project operates on a wider level, and why we decided to do things a certain way / use the technologies we used.

## Structure

The structure of this project can be broken into 5 main sections:

1. **Backend**
2. **Frontend**
3. **Database**
4. **Image Classification**
5. **Hardware**

I'll now analyse each section individually and discuss the technologies used in each.

## 1. Backend

The backend of our project has 3 main parts all written in Python: the controller which keeps state and accesses information from the database, the websocket API which serves information from the controller to the frontend, and object detection which detects key steps from objects in images utilising a convoluted neural network.

### The Controller

The controller is fairly simple and uncomplicated, we use it to keep state and provide functionality to the application although it doesn't implement many technologies.

### Websocket API

Our API uses Python's websocket and asyncio packages to handle incoming and outgoing websocket messages.

We chose to use a websocket to avoid "long polling" a RESTFUL API (where you have to spam an api to check for updates). Websockets allow for bi-directional communication allowing us to send messages from the backend to the frontend without a request. This is particularly useful when updating the recipe step to the frontend.

### Object Detection

This is our most complicated part of the backend. Firstly, the object detection code runs parallel to the controller and api. This is to make sure we can continue running the object detection smoothly to avoid slow or inconsistent responses to user input. We use python's threads 

Secondly we use a few technologies to implement our main object detection code:
- YOLO (Ultralytics)
- SuperVision
- CV2

CV2 is used to get frames from a live video steam and we use YOLO and SuperVision to run our convoluted neural network (CNN) over these frames.

Our CNN is pre-trained and then trained on top with our specific data to be able to identify key steps in the recipes. Sadly at the moment it is not general and will only work for our pre-programmed recipes.

## 2. Frontend

Our frontend is built using the vue.js framework and SCSS as a CSS post-processor. We also use electron to sandbox our vue.js code in the event we want to run it as a desktop or phone app instead of a web app. This gives our app flexibility to be run nearly anywhere.

We chose Vue.js and SCSS because we already had previous experience in it as a team and it has a simple developer workflow which makes it easy to learn. Like many frameworks, Vue.js has an easy to use components system which can speed up development by improving code re-usability. Another framework which came close was Svelte as it has an even simpler workflow although vue.js was chosen due the the teams experience in it.

node.js and npm is also used to run the frontend in a dev mode and also install packages to be used on the frontend. Some of these packages include SASS, vue-router, and the vue-electron plugin.

## 3. Database

Our database was originally a JSON file which worked fine and allowed us to quickly make decisions about how the database was going to be laid out. At the time, it helped to have the ability to change the database quickly in a text editor. However, as the database became larger and it was proven that we would have to allow users of the app to add to the database through the frontend application, we decided to port over to a MySQL database.

The perks of a MySQL database are that it is easier to maintain, read, and programmatically add data to. Using queries we could quickly get and update data.

## 4. Image Classification

The image classification is, in part, mentioned in **1. Backend > Object Detection**. In this section I will go into more depth about how our CNN is made and what we use to train it.

As mentioned previously, our CNN is pre-trained on YOLO's model (you only look once) and then we add to this by adding our own data. In this case, our data is pictures of recipes and ingredients we have made / prepared. We then use Roboflow to "tag" these images, highlighting the important parts of the image and thus classifying them as such. For example, we would classify the part of an image depicted a red onion as `red_onion` this way when used in object detection, the tag `red_onion` would indicate a red onion has been identified.

To increase the resistance and stability of our model we introduced a lot of null data and used a sliding average in its implementation, where we used 5 frames to assess the current state instead of relying on one frame. This sliding average reduces the chance of outliers and "blips" having an effect on our object detection.

We also made the decision for our model to identify hands so we can prevent 


## 5. Hardware

Hardware-wise we are using a raspberry pi with 2 cameras attached to provide data-streams for object detections. One camera is for the prep area and the other for the cooker area. The raspberry pi runs ubuntu server and will locally host the backend.