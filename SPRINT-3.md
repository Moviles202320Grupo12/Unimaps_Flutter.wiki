Sprint 3 - Flutter team


## Business questions relevant to the sprint 💼 

### 1. What is the operating system of the devices on which the application is installed?

In order to implement this bussiness question, we needed to add this to the code:

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/69768847/5b41825d-2887-4763-8168-e24ebd5ab797)

The DeviceInfoPlugin() allows us to know different information about the device that the application is being used in, and also what is the operative system of the device. The plugin also provides a data method that returns platform-specific device information in a generic way, which can be used for crash-reporting purposes.

However, the data provided by this data method is currently not serializable (i.e. it is not 100% JSON compatible) and shouldn't be treated as such.

In the app it looks as following:


### 2. What is the average app usage time?

For tracking the time a user spends using the app we handled the application lifecycle, where we counted the seconds a user was using the app and also took into account other states like the app being paused or inactive to stop the timer and only track active time. 

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/60227151/fc6097e3-2484-4cdc-837b-c164a86a5eea)


To implement this we initialized a timer and a count, that we used to add a second to the count and refresh the state via the init function. 
To add the logic that detects application states and takes that into account when pausing or resuming the timer, we added the mixin WidgetBindingObserver, and added an instance of the observer in the init function, and removed an instance when disposing. 

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/60227151/1f47373d-84d4-421d-8836-1dc5cbf4f2ed)

We also used the method didChangeAppLifecycleState from this mixin. Within this method we handled the logic for the 4 states the app can be in: resumed, paused, inactive and detached. 
So if the app is active, which is determined by the didChangeAppLifecycleState, then one second is added to the count variable from the timer, it the app is in another state for example paused or inactive, the timer is frozen until the user continues interacting with the app and it resumes an active state. 
Finally if the app is in a detached state it means the app is closed and the count variable is reset to start the count over again.

### 3. Which is the most used way to log in?

We implemented two robust authentication methods designed to enhance security and provide convenient sign-in options for our users.

#### 1. Standard Email and Password Authentication:
Our traditional sign-in method employs a tried-and-true email and password combination. Users are prompted to create a unique password during their registration process, which must meet our complexity requirements to ensure strong security. This password is then hashed and stored securely within our database in **Firebase**. At each login attempt, the entered password is hashed using the same cryptographic hashing algorithm and compared against the stored hash. This method provides a fundamental level of security by ensuring that users' actual passwords are never stored or transmitted in plain text.
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/08a95271-79c3-416d-a5e4-6ca855a79755)

#### 2. Google Authentication Integration:
In our pursuit to offer a more streamlined sign-in experience, we have integrated Google Authentication as our second method. This system leverages OAuth 2.0 protocol for authorization, allowing users to sign in with their Google accounts. This method provides enhanced security by enabling two-factor authentication if the user has it enabled for their Google account. The authentication flow begins with the user selecting the "Sign in with Google" option. They are then redirected to Google's sign-in page, where they enter their Google credentials. Upon successful authentication, Google sends a token back to our system, which is then used to access the user's profile information and facilitate a seamless sign-in experience. This process allows users to bypass remembering an additional password and reduces the risk of password fatigue.
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/98a0cc2d-83ea-4a4a-8a74-a843a72f0956)

The next image show the user information in the database (firebase), we can see the info about normal users (email and password) and google users (people who login using Google accounts)

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/895582d8-d355-48e4-8655-d7649b6290e4)

According with the last information we created the next code to know what method is the most used in our app.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/0ea4be93-65eb-45f2-bac7-899e5da9b369)

The last code allows us know the most used method for our authentification, and the results are that the most used method is the normal way because the users don't have to login in the google platform.

### 4. How many coupons are claimed by users?
In order to implement this BQ was necessary to fully implement the functionality of walking points. This feature counts the steps of the user with the app open and according to this score allows the user to claim coupons.
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/1648f184-9915-4fcf-8533-ee951bf0660d)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/bead8265-4229-4aa0-8bfa-c2d904703d62)
In consequence, the way to produce more value out of this question is by measuring which coupon is more wanted and claimed by the users. In order to do that, we create an attribute to keep the count of times that all users hace claimed each coupon, as you can see:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/30a10f02-ce04-459d-9b4f-26131455cd78)
And the counter adds one when the button to get the QR image is pressed, as you can see in the code:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/dc883abd-952b-4e2a-9fc4-cc571b7635a1)
But, how to show the information? We tought that showing a bar chart could be useful to understand the usage of the coupons, so we code a web app to display the info, the code of the app can be found in the repository, but is also show here:
First, we create the app with npm and get the credentials:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/2209faee-8f86-4eef-bba1-f3267a83f159)
Finally we display the information
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/34dbc168-8322-4080-8455-adcadfd0cb9b)  
And in the browsers it looks like this:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/d9a0733c-c7b5-49ab-9d4b-7888e0c22937)

## Eventual connectivity strategies 🌐


### Map connectivity management: 
The map navigation and visualization features are disabled when there is no internet connection. Nevertheless, to avoid any connectivity antipatterns the app informs the user of this situation indicating that it is not possible to navigate and visualize the map without an internet connection and as soon the connection returns the map will be displayed again.

### Managing Photo Info 
Several features such as Lost Property, Tutors and Events, has to load images directly from the cloud. That creates a eventual connectivity that needs to be handle. In order to achieve that, we implemented cache strategies to bring the photos to the app in the moment the app is opened. In case that the app erases that cache, the app showsa default image in order to avoid showing a weird error message, here you found the code:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/45677c92-f6e6-441f-a49e-5167110a2f1e)  
Also, here it is the view before and after losting connectivity and cache info:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/a7dd0f0d-c59a-4de8-8ba4-7c327a8e0770)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/84c45ce1-7b57-417d-8811-2313e7179df9)


## Local storage strategies 🗄️
### DataBases
To the local storage Strategies we create repositories who gather all the infomartion related to each of the different data bases of the  cloud. This repository classes are useful as local databases to keep displaying information even without connection.
For the creation of this databases we capture snapshots of the informatino in cloud and store them according to the models created for each feature. Also, it is important to mention that, given that we did not use a specific library or databases software, we also need to implement methods in flutter for the traditional crud processes. 
Now, we are going to show the snippets of code that contain this info for each feature:

*  **Lost Property**:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/120b7513-8b56-4a4d-8281-e899dd390f9f)
*  **Events**:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/6cdfb461-4036-4028-97ca-8f88aceecf16)
* **Tutors:**
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/ac817fd6-789a-4f82-89e0-3c351001c888)

## Multi-threading/Concurrency strategies 🧵

### Futures Usage:

In order to get the best performance of the app with any phone, we implement futures to create a concurrency strategy that takes the best advantage of the processor of the phone. We implement the futures as asynchronous functions to all the crud operations that involve the cloud. That way, we can use the processor of the phone whiel waiting for the results of the different requests. As an example, We will show the methods of the tutors_repository, but any repository of the app has the same management:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/6cd91014-255b-4a0e-85ec-51dd8bf5e758)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/4942ae0a-b8a7-4210-af41-d4ae405797a6)
As a consequence, we use future builders to display this information in the different views:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/4006db5d-e2eb-4f89-8cda-008ac4e5f938)

### Asynchronous functions:
To manage the interaction with  other apps of the phone we create asynchronous functions that do not depend on the app processes to display. As an example, in the case of the events feature, the user can not make a new event, but he can suggest one by making an email. The mail manager app displays as a asynchronous function, because is not related with the rest of the app, as you can see:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/16a5c49c-78c7-404f-9422-dfed279f906d)
## Caching strategies  📂
For this sprint, we implement the following strategy in order to take advantage of the phones's cache:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/f6ea347e-7bf2-493d-b218-88268974e025)

### Images in Cache:
As you see before, we create a method in which, using the traditional networks_cache libraries of flutter, we state that the images always will be fetched form internet. incase nothing in retrieved, the images will also be in cache. Finally, if cache is erased by other app or by the user, the app displays a default image located in local storage, as you can see:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/91d7a624-82c6-42d4-b533-4333f10fe0da)

## List of Features 🌟


## Sprint 2 Features

### a. 1 functionality that uses at least one sensor in the phone: Map

To implement the map functionality in the app, we utilized **Google's Maps API.** The code snippet below demonstrates how the map is integrated into the Flutter application:

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/4a79f367-dae7-4892-8084-85e6bec028d0)

or you can see the code in the next link [Map code](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/blob/main/stuzonefinal/lib/src/features/core/screens/map.dart)

This map feature leverages the phone's GPS sensor, which the user must activate manually. The GPS sensor provides real-time location data, allowing the map to center around the user's current position. This enhances the user experience by offering a personalized, location-based service.

The next video shows how the feature is used in our app [Video Map Feauture](https://youtu.be/8fMoAzUAFWs)


### b. 1 functionality that answers type 2 questions: BQs

Through a method we implemented on different views we were able to generates statistics that we added to the dashboards presented. This information was the feature we used to answer the type 2 business questions we had identified, this will help us improve the user experience of the application in future releases.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/cf5a1958-f577-48ad-b831-fc9d389e9996)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/73656763-a13b-473c-8059-5ccac6a2b26d)

### c. 1 functionality that is context aware: Maps

The map functionality in the application is context-aware, meaning it adapts and responds to the user's current environment or situation. This is achieved through a combination of the phone's GPS sensor and Google's Maps API. The GPS sensor provides real-time location data, allowing the map to automatically center around the user's current geographical position. This offers a personalized experience, as the map will display relevant nearby landmarks, roads, and other features based on where the user is located.

Additionally, Google's Maps API has the capability to download map data for offline use. This means that even if the user loses internet connectivity, the map can still function using the cached data, making it context-aware of the user's connectivity status. This seamless integration of real-time location tracking and offline capabilities ensures that the map feature is highly responsive to the user's specific context, thereby enhancing usability and engagement.


### d. 1 functionality that is considered smart features: Pedometer

To implement a functionality that is consider a smart feature we implement a Pedometer into our app. The view below demonstrates how the pedometer is integrated into the Flutter application:

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/60227151/9c39160f-b0d4-47c9-82e8-dd7475e97bb1)

Whit these we use the sensor located in the device to measure and track a person's physical activity, primarily counting the number of steps they take throughout the day. Witht that information we know how many steps these person make in the day an with a gamification system we can give the users disccounts and other rewards.


### e. 1 functionality that allows users authentication: Login

To implement a functionality that allows the user to authenticate, we implement sign in form and a sign up form. The code snippet below demonstrates how this functionalities are integrated into the Flutter application:

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/60227151/cd56d123-66bd-4f40-805e-893c434ad68c)

With this feature we assure that the user can authenticate to our app, allowing him to have his own profile. We make these possible using a database that is deployed on Firebase and saves all the users and passwords that register in our app.


### f. 1 functionality that uses external services. (One functionality different from authentication should be connected to the backend): 

To implement a functionality that is uses external services, we implement a three of these. The Google Maps Api, Google Sign In Authentication and the Facebook Sign In Authentication. The code snippet below demonstrates how this functionalities are integrated into the Flutter application:

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/4a79f367-dae7-4892-8084-85e6bec028d0)
![Screenshot 2023-10-03 211741](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/60227151/1ae6b05e-091c-4bea-ab5e-aab1891d9be9)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/60227151/e1df7508-9b97-400d-9ec7-6f19ac89e5e9)

With these functionalities the user can log in to our app not only signing up into our database but also with his Facebook or Google account. Also, he can interact with the map that we display in the app and use to navigate around the campus.

## Sprint 3 Features

### a. Specify what are your BQs for this sprint.

### 1. What is the operating system of the devices on which the application is installed?

In order to implement this bussiness question, we needed to add this to the code:

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/69768847/5b41825d-2887-4763-8168-e24ebd5ab797)

The DeviceInfoPlugin() allows us to know different information about the device that the application is being used in, and also what is the operative system of the device. The plugin also provides a data method that returns platform-specific device information in a generic way, which can be used for crash-reporting purposes.

However, the data provided by this data method is currently not serializable (i.e. it is not 100% JSON compatible) and shouldn't be treated as such.

In the app it looks as following:



### 2. What is the average app usage time?

For tracking the time a user spends using the app we handled the application lifecycle, where we counted the seconds a user was using the app and also took into account other states like the app being paused or inactive to stop the timer and only track active time. 

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/60227151/fc6097e3-2484-4cdc-837b-c164a86a5eea)

To implement this we initialized a timer and a count, that we used to add a second to the count and refresh the state via the init function. 
To add the logic that detects application states and takes that into account when pausing or resuming the timer, we added the mixin WidgetBindingObserver, and added an instance of the observer in the init function, and removed an instance when disposing. 

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/60227151/1f47373d-84d4-421d-8836-1dc5cbf4f2ed)

We also used the method didChangeAppLifecycleState from this mixin. Within this method we handled the logic for the 4 states the app can be in: resumed, paused, inactive and detached. 
So if the app is active, which is determined by the didChangeAppLifecycleState, then one second is added to the count variable from the timer, it the app is in another state for example paused or inactive, the timer is frozen until the user continues interacting with the app and it resumes an active state. 
Finally if the app is in a detached state it means the app is closed and the count variable is reset to start the count over again.

### 3. Which is the most used way to log in?

We implemented two robust authentication methods designed to enhance security and provide convenient sign-in options for our users.

#### 1. Standard Email and Password Authentication:
Our traditional sign-in method employs a tried-and-true email and password combination. Users are prompted to create a unique password during their registration process, which must meet our complexity requirements to ensure strong security. This password is then hashed and stored securely within our database in **Firebase**. At each login attempt, the entered password is hashed using the same cryptographic hashing algorithm and compared against the stored hash. This method provides a fundamental level of security by ensuring that users' actual passwords are never stored or transmitted in plain text.
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/08a95271-79c3-416d-a5e4-6ca855a79755)

#### 2. Google Authentication Integration:
In our pursuit to offer a more streamlined sign-in experience, we have integrated Google Authentication as our second method. This system leverages OAuth 2.0 protocol for authorization, allowing users to sign in with their Google accounts. This method provides enhanced security by enabling two-factor authentication if the user has it enabled for their Google account. The authentication flow begins with the user selecting the "Sign in with Google" option. They are then redirected to Google's sign-in page, where they enter their Google credentials. Upon successful authentication, Google sends a token back to our system, which is then used to access the user's profile information and facilitate a seamless sign-in experience. This process allows users to bypass remembering an additional password and reduces the risk of password fatigue.
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/98a0cc2d-83ea-4a4a-8a74-a843a72f0956)

The next image show the user information in the database (firebase), we can see the info about normal users (email and password) and google users (people who login using Google accounts)

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/895582d8-d355-48e4-8655-d7649b6290e4)

According with the last information we created the next code to know what method is the most used in our app.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/0ea4be93-65eb-45f2-bac7-899e5da9b369)

The last code allows us know the most used method for our authentification, and the results are that the most used method is the normal way because the users don't have to login in the google platform.

### 4. How many coupons are claimed by users?
In order to implement this BQ was necessary to fully implement the functionality of walking points. This feature counts the steps of the user with the app open and according to this score allows the user to claim coupons.
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/1648f184-9915-4fcf-8533-ee951bf0660d)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/bead8265-4229-4aa0-8bfa-c2d904703d62)
In consequence, the way to produce more value out of this question is by measuring which coupon is more wanted and claimed by the users. In order to do that, we create an attribute to keep the count of times that all users hace claimed each coupon, as you can see:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/30a10f02-ce04-459d-9b4f-26131455cd78)
And the counter adds one when the button to get the QR image is pressed, as you can see in the code:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/dc883abd-952b-4e2a-9fc4-cc571b7635a1)
But, how to show the information? We tought that showing a bar chart could be useful to understand the usage of the coupons, so we code a web app to display the info, the code of the app can be found in the repository, but is also show here:
First, we create the app with npm and get the credentials:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/2209faee-8f86-4eef-bba1-f3267a83f159)
Finally we display the information
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/34dbc168-8322-4080-8455-adcadfd0cb9b)  
And in the browsers it looks like this:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/d9a0733c-c7b5-49ab-9d4b-7888e0c22937)


### b. Specify what is your eventual connectivity strategy(ies).

### Map connectivity management: 
The map navigation and visualization features are disabled when there is no internet connection. Nevertheless, to avoid any connectivity antipatterns the app informs the user of this situation indicating that it is not possible to navigate and visualize the map without an internet connection and as soon the connection returns the map will be displayed again.

### Managing Photo Info 
Several features such as Lost Property, Tutors and Events, has to load images directly from the cloud. That creates a eventual connectivity that needs to be handle. In order to achieve that, we implemented cache strategies to bring the photos to the app in the moment the app is opened. In case that the app erases that cache, the app showsa default image in order to avoid showing a weird error message, here you found the code:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/45677c92-f6e6-441f-a49e-5167110a2f1e)  
Also, here it is the view before and after losting connectivity and cache info:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/a7dd0f0d-c59a-4de8-8ba4-7c327a8e0770)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/84c45ce1-7b57-417d-8811-2313e7179df9)

### c. Specify what is your local storage strategy(ies).

### DataBases
To the local storage Strategies we create repositories who gather all the infomartion related to each of the different data bases of the  cloud. This repository classes are useful as local databases to keep displaying information even without connection.
For the creation of this databases we capture snapshots of the informatino in cloud and store them according to the models created for each feature. Also, it is important to mention that, given that we did not use a specific library or databases software, we also need to implement methods in flutter for the traditional crud processes. 
Now, we are going to show the snippets of code that contain this info for each feature:

*  **Lost Property**:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/120b7513-8b56-4a4d-8281-e899dd390f9f)
*  **Events**:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/6cdfb461-4036-4028-97ca-8f88aceecf16)
* **Tutors:**
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/ac817fd6-789a-4f82-89e0-3c351001c888)

### d. Specify what is your multi-threading strategy(ies).

### Futures Usage:

In order to get the best performance of the app with any phone, we implement futures to create a concurrency strategy that takes the best advantage of the processor of the phone. We implement the futures as asynchronous functions to all the crud operations that involve the cloud. That way, we can use the processor of the phone whiel waiting for the results of the different requests. As an example, We will show the methods of the tutors_repository, but any repository of the app has the same management:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/6cd91014-255b-4a0e-85ec-51dd8bf5e758)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/4942ae0a-b8a7-4210-af41-d4ae405797a6)
As a consequence, we use future builders to display this information in the different views:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/4006db5d-e2eb-4f89-8cda-008ac4e5f938)

### Asynchronous functions:
To manage the interaction with  other apps of the phone we create asynchronous functions that do not depend on the app processes to display. As an example, in the case of the events feature, the user can not make a new event, but he can suggest one by making an email. The mail manager app displays as a asynchronous function, because is not related with the rest of the app, as you can see:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/16a5c49c-78c7-404f-9422-dfed279f906d)


### e. Specify what is your caching strategy(ies).

### Images in Cache:
As you see before, we create a method in which, using the traditional networks_cache libraries of flutter, we state that the images always will be fetched form internet. incase nothing in retrieved, the images will also be in cache. Finally, if cache is erased by other app or by the user, the app displays a default image located in local storage, as you can see:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/91d7a624-82c6-42d4-b533-4333f10fe0da)


### Ethics component video:

https://www.youtube.com/watch?v=XRHXQG9A_hw&ab_channel=MateoGutierrez