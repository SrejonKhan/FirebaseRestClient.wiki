## Setup Unity Project
After [importing to your project](https://github.com/SrejonKhan/FirebaseRestClient/wiki/Installation), **Open Settings from (Edit -> Project Settings -> Firebase Rest Client).** This is where we will set all api configuration.

<p align="center">
  <img height="75%" src="https://i.ibb.co/GtvhkVK/configuration-snap.png">
</p>

## Setup Firebase Project (Recommended)

1. Go to Google Cloud Platform and [Create a Project](https://console.cloud.google.com/projectcreate)
   ![step_zero](https://i.ibb.co/09fkH4L/create-proj-auth-0.png)
2. Go to [Firebase Console](https://console.firebase.google.com/) and Create New Project. While creating project, **make sure to connect GCP Project** rather than creating new one.
   ![step_one](https://i.ibb.co/tPgspkP/create-proj-auth-2.png)
3. After creating Firebase Project, enable your desired service(s) e.g Authentication / Realtime Database.
4. Remember, for **Web API Key**, you need to enable Authentication. Else, it will be empty.
   ![step_two](https://i.ibb.co/Fb6RtJ2/create-proj-auth-3.png)

This is recommended way to set up the project if you're planning to add authentication. If you're only planning to use Realtime Database with no authentication, try the below procedures. Please keep in mind, if you connect your **Firebase Project with GCP Project**, there are some things to remember. For instance, if you delete Firebase Project, it will delete your GCP project too.

## Setup Firebase Project (Shortcut)

1. Go to [Firebase Console](https://console.firebase.google.com/) and Create New Project. This time, no need to connect any GCP Project.
2. After creating Firebase Project, enable your desired service(s) e.g Authentication / Realtime Database.
3. Remember, for **Web API Key**, you need to enable Authentication. Else, it will be empty.

If you follow this procedure and planning to add Google Sign-In SDK, you may face some problems with ClientId and Secret. **It's better to follow recommended procedure to avoid any unwanted problem.**