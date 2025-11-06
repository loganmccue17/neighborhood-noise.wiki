# Architecture

![alt](https://github.com/loganmccue17/neighborhood-noise/blob/main/docs/images/Architecture.drawio.png)

## Frontend Architecture

The frontend for Neighborhood noise is created using Flutterflow. This tool is a visual development platform that lets users create apps with minimal to no code. It also lets users create UI via drag and drop mechanics.

### Components

- **Pages**: Represent different screens for the app. Pages in our app are composed of widgets and layout elements
- **Widgets**: Provided by flutterflow but also customizable. Some ones that we used include the **Button**, **TextField** and **ListView**

Our UI was designed using a tool called Figma which let us easily create UI wire-frames without needing to plan with columns and rows. 

### Backend Interaction
Flutterflow talks to the backend via API calls to Firebase and Firestore. This is integrated into Flutterflow so no extra code was needed to enable this feature. 

## Backend Architecture

The backend of Neighborhood Noise utilizes Firebase to store and process data. Firebase is a noSQL database and runs using JSON objects instead. 

### Components
- **Firestore**: Stores any data that we wish it to store including for example user data. 
- **Firebase Authentication**: Enables email authentication when logging in
- **Firebase Analytics**: Lets us analyze events sent to Firebase using built in google analytics. 

### Firebase Analytics

Collects data about app usage and custom events
- User activities
- Retention rates and active users
- User flow regarding onboarding and registration 
- Specific Button Presses

**_Currently Firebase custom events do not work with Flutterflow so only user activities and retention rates are able to be measured_**


### Frontend Interaction
The backend of our app provides the database services and authentication services for our app to work. It enables us to store data and run cloud functions independent of the app that is stored on a device. 



