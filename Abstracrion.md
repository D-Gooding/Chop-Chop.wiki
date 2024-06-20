## gpt attempt

The project is structured into five main sections: Backend, Frontend, Database, Image Classification, and Hardware. The backend comprises a controller, websocket API, and object detection written in Python, utilizing technologies like YOLO, SuperVision, and CV2 for image analysis. The frontend is built using Vue.js and SCSS, with electron for flexibility in deployment. The database transitioned from JSON to MySQL for scalability and ease of management. Image classification involves pre-trained CNN models enhanced with custom data, using techniques like tagging and sliding averages for stability. Hardware-wise, a Raspberry Pi with two cameras running Ubuntu Server hosts the backend, providing data streams for object detection.


## connor attempt

Chop Chop aims to serve as the heart of a smart kitchen setup. Our idea is to allow users to progress recipes hands-free by identifying key steps in a recipe using cameras and computer vision. In the future it could act as an aid to train new chefs by identifying cuts and judging how well users are cooking; or as an accessible aid for disabled or elderly cooks. It has been built with the idea of being fully integrated into a kitchen a built in monitor and cameras with lights under cabinets.

Chop Chop employs a python backend to host a websocket API, YOLOv8 CNN model, and connect to a MySQL database. This serves data from the database and steps identified by the cameras to the frontend. Our frontend consists of a vue.js web application which can also be bundled into a electron application, this is designed to allow users to easily interact with the system on any device. The hardware consists of two cameras, one above the prep area, one above the cooker area, these connect to a Raspberry Pi which hosts the backend and distributes information to connected clients.

## Jack attempt

Chop Chop is the future of smart kitchens. With Chop Chop, users can progress through recipes hands and hassle free as our artificial intelligence system will be with them through all the steps. It uses image detection to understand how far through the recipe the user is and progresses recipe steps in real time to always keep up. It has been built so that it can be simply integrated with a tablet screen into a kitchen counter and with cameras that can be built into the underside of cabinets.

Chop Chop employs a python backend to host a websocket API, YOLOv8 CNN model, and connect to a MySQL database. This serves data from the database and steps identified by the cameras to the frontend. Our frontend consists of a vue.js web application which can also be bundled into a electron application, this is designed to allow users to easily interact with the system on any device. The hardware consists of two cameras, one above the prep area, one above the cooker area, these connect to a Raspberry Pi which hosts the backend and distributes information to connected clients.