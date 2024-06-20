## Overview

![Architecture](uploads/49cb784a7bceb44b7a9fdce0ce97a9ee/Architecture.png)

This section provides a overview of the fundamental aspects of the app's architecture. It outlines the primary components, namely the frontend, backend, API, and the database.

### Architectural Overview

The system will communicate by sending information to the frontend from the backend via the Flask API. The database will send it's information to the backend.

### Backend Architecture

The backend comprises three essential sectors:

1. Object Detection: This sector uses a machine learning model to process the video feed, returning true/false outputs based on the presence or absence of specific objects.

2. Interpreter: After the controller passes the criteria for a step from the database, the interpreter will reformat it and compare it to the outputs of Object Detection. If the criteria has been fulfilled, the interpreter sends a message to the Controller to progress the recipe. It dynamically initializes with each new recipe.

3. Controller: The cornerstone of the backend, the Controller retrieves and divides data from the database, and sends recipe steps to the API for use in the frontend. The Controller initializes upon the app's launch, ensuring a stable framework and ability to control the whole app.

### Database

The database structure is designed with simplicity in mind. We opted for a one JSON file to store recipe-related information. This approach offers a convenient alternative to a conventional SQL database, reducing unnecessary complexity. Given the current scope of three recipes, this approach seems to be the best course of action