Sprint 3 - Kotlin team

## List of Features 🌟

## Eventual connectivity strategies 🌐


### Map connectivity management: 
The map navigation and visualization features are disabled when there is no internet connection. Nevertheless, to avoid any connectivity antipatterns the app informs the user of this situation indicating that it is not possible to navigate and visualize the map without an internet connection and as soon the connection returns the map will be displayed again.

### Managing Photo Info 
Several features such as Lost Property, Tutors and Events, has to load images directly from the cloud. That creates a eventual connectivity that needs to be handle. In order to achieve that, we implemented cache strategies to bring the photos to the app in the moment the app is opened. In case that the app erases that cache, the app showsa default image in order to avoid showing a weird error message, here you found the code:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/45677c92-f6e6-441f-a49e-5167110a2f1e)  
Also, here it is the view before and after losting connectivity and cache info:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/a7dd0f0d-c59a-4de8-8ba4-7c327a8e0770)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/84c45ce1-7b57-417d-8811-2313e7179df9)




## Business questions relevant to the sprint 💼 

### 1. What is the operating system of the devices on which the application is installed?



### 2. What is the average app usage time?




### 3. Which is the most used way to log in?



### 4. How many coupons are claimed by users?
In order to implement this BQ was necessary to fully implement the functionality of walking points. This feature counts the steps of the user with the app open and according to this score allows the user to claim coupons.
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/1648f184-9915-4fcf-8533-ee951bf0660d)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/bead8265-4229-4aa0-8bfa-c2d904703d62)
In consequence, the way to produce more value out of this question is by measuring which coupon is more wanted and claimed by the users. In order to do that, we create an attribute to keep the count of times that all users hace claimed each coupon, as you can see:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/30a10f02-ce04-459d-9b4f-26131455cd78)
And the counter adds one when the button to get the QR image is pressed, as you can see in the code:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/dc883abd-952b-4e2a-9fc4-cc571b7635a1)


## Eventual connectivity strategies 🌐


### Map connectivity management: 
The map navigation and visualization features are disabled when there is no internet connection. Nevertheless, to avoid any connectivity antipatterns the app informs the user of this situation indicating that it is not possible to navigate and visualize the map without an internet connection and as soon the connection returns the map will be displayed again.

> **Important note:** According to Google Maps Platform Service Specific Terms, is against Google policy to cache the whole Google maps and navigation. The only part of the Google Maps API the app can cache is certain geocoding results (and even then, only certain results, and only for a limited time). There is no way to cache the interactive maps on the app server. Source: [Google Maps Platform Service Specific Terms](https://cloud.google.com/maps-platform/terms/maps-service-terms/)

**View of the map with internet connection:**

<img width="364" alt="Captura de pantalla 2023-11-02 a la(s) 11 05 56 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/2a509ddf-5ee9-4152-aad2-7565ca31a42f">


**View of the map without internet connection:**

## Local storage strategies 🗄️


## Multi-threading/Concurrency strategies 🧵

### Corutines and asynchronous functions:

* **Database Management:** To implement a concurrency strategy in the StuZone mobile app, we leverage **coroutines and asynchronous functions** in Kotlin for all Firebase database-related read and write operations. This approach is applied across several key features, including:

* **Log-in Feature:** For the Log-In feature we used Coroutines to deal with concurrency, as we can see in the below image the code starts by initializing a CoroutineScope with the `Dispatchers.Main` context. This sets up a coroutine scope that allows to launch of coroutines on the main thread for Android UI operations.

<img width="896" alt="Captura de pantalla 2023-11-02 a la(s) 2 36 14 a  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/0a1549c5-84e3-4e05-ac76-0b3feb28ba46">

Inside the coroutine scope, a new coroutine is launched using the launch builder. This coroutine is responsible for running the asynchronous operation, specifically the `verifyUserLogIn` function.

Within the launched coroutine, there's a call to the verifyUserLogIn function. This function connects to a database (Firestore) and performs an asynchronous query to verify user login credentials. This operation doesn't block the main thread because it's running in a coroutine on a different thread (`Dispatchers.Main` is for UI operations).

* **Async Functions:** For the usage and management of asynchronous functions a package called `asynctasks` was created where all asynchronous functions were defined:

<img width="205" alt="Captura de pantalla 2023-11-02 a la(s) 2 45 40 a  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/491c0235-bf21-47b9-999a-228370ad8600">

As is possible to see in the image a Kotlin class called `DBAsyncTask` was created. This is the connection manager of the Firestore database. All write/read operations in this class are managed in an asynchronous way. For instance, for the Log-In feature:

<img width="718" alt="Captura de pantalla 2023-11-02 a la(s) 2 47 52 a  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/949c2432-faef-4dce-b3b2-665c77f27bb5">

The `verifyUserLogIn` function provided is an asynchronous function in Kotlin that connects to a database, specifically Firestore, to verify user login credentials. Let's break down how concurrency works in this function:

1. The `verifyUserLogIn` function starts by declaring a mutable list dataSet to hold the result data, which will be a list of UserModel objects.
2. It uses the try block to handle exceptions that might occur during the database operation.
3. Inside the `try` block, the function makes an asynchronous database query using Firestore's Kotlin extension function `get().await()`. This is the point where concurrency is involved because the function initiates a non-blocking database query and continues to execute other code while waiting for the query result.
4. Once the query result is available, it's stored in the `snapshot` variable. The function then checks if the snapshot is not empty, which means that at least one document matching the query criteria was found.

Concurrency in this function is primarily focused on the database query part. The query is asynchronous, meaning **it doesn't block the execution of the function**. The function can continue executing other code while it waits for the query result. This is achieved using Kotlin's coroutines and the `await()` extension function, which allows writing asynchronous code in a more sequential and readable manner.

By addressing this concurrency strategy of coroutines in Android, we can offload time-consuming operations from the main thread to keep our app responsive while providing a good user experience and avoiding any blocking of the main thread of the app.

## Caching strategies  📂

### Events Feed Cache:
A caching strategy is implemented to store and retrieve a list of events. The caching strategy uses a text-based file in the app's cache directory to save and load the list of events.

Here's a breakdown of the caching strategy in this code:

1. saveEventsToCache(events: List<Event>): This function is responsible for saving the list of events to a text file in the app's cache directory. 

![SAVECACHE](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/a409ed0f-d00e-449d-a397-2bd98bdd7d48)

It does the following:

*        Opens a file named "events_cache.txt" for writing in the cache directory.
*        Converts the list of events to a JSON format using the Gson library.
*        Writes the JSON data to the cache file and closes the file.

2.  loadEventsFromCache(): This function is responsible for loading the list of events from the cache. 
![LAODCACHE](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/1e139bbe-9a68-4308-b363-623d2b0e6651)

It does the following:

*         Attempts to open the "events_cache.txt" file in the cache directory for reading.
*         If the file exists, it reads the JSON data from the file.
*         Converts the JSON data back into a list of events using the Gson library and a TypeToken.

The purpose of this caching strategy is to store the list of events locally on the device for offline use. When the app is launched or when there is no internet connectivity, the code attempts to load the events from the cache. If the cache file doesn't exist or there is an issue with reading it, the app displays a message indicating that there is no internet and that the events will be loaded when internet connectivity is available.

This approach is useful for improving app performance and ensuring that users can access event data even when they are not connected to the internet. It's a common strategy for mobile apps that need to handle offline scenarios. The code uses the Gson library for JSON serialization and deserialization of event data.