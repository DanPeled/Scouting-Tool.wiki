# Configuring your database & Firebase project
In order to link your scouting site to your own database:
1. Create a new [Firebase](https://firebase.google.com/) project by navigating to the firebase website, and pressing the `Get Started` button and then pressing `Create a project`.
2. In the `Project overview` page, press the `Web` option in order to configure your project's web connection.
3. Navigate to your project settings and keep the `firebaseConfig` details. e.g 
```js
firebaseConfig = {
  apiKey: "myAPIKey",
  authDomain: "myAuthDomain",
  projectId: "myProjectId",
  storageBucket: "myStorageBucket",
  messagingSenderId: "myMessagingSenderId",
  appId: "myAppId",
  measurementId: "myMeasurmentId"
};
```
4. Press the `Build` menu presented in the left side of the page, and choose `Firestore Database`.
5. Press the `Create database` button and configure your database.
6. Go to the [`lib/services/firebase/firebase_api.dart`](https://github.com/DanPeled/Scouting-Tool/blob/master/lib/services/firebase/firebase_api.dart) file and modify the following lines to use your firebase project details:
```dart
Future<void> initialize() async {
    // ...
	app = await Firebase.initializeApp(
      options: FirebaseOptions(
        apiKey: "<your apiKey>",
        appId: "<your appId>",
        messagingSenderId: "<your messaginSenderId>",
        projectId: "<your projectId>",
        storageBucket: "<your storage Bucket>",
      ),
    );
	// ...
  }
```
Firebase documentation can be found [here](https://firebase.google.com/docs/firestore/quickstart)