
## 1. VALUE PROPOSITION
Propose and justify the value proposition of your app basing on
your implemented features, implemented business questions, proposed revenue
model, and collected data.
In order to answer this question, we need to first understand what did we understand for value proposition. With that in mind, we recall the definition made by the teachers in the course slides
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/84f8e5f7-b22a-44f8-a267-086eb4c2be33)
That said, and thinking that we have different clients and users, we think that is important to do a differentiation between the value proposition for our users(UniAndes Students) and our clients (Advertised Companies). With that in mind, we made the following canvas to understand the value propsition for both sides and the reasons to support them.
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/57de2b1a-2f08-4938-8426-121fbab04b33)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/5c2c4e87-d668-467a-b328-eb2348333905)




## 2.MICROOPTIMIZATIONS
 Design, implement and justify micro-optimization strategies within
the app. For this you have to first evaluate the performance using the profiling tool
before the micro-optimization implementation, then implement the optimization,
finally use the profiling tool again to test the modified features.
### 2.1. Profiling before optimizations:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/7ebd6eae-48de-49fe-be00-36e48a267f8a)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/de04936f-b0dc-41e5-a453-cf09cbd62abd)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/0a66b102-be8a-4362-817b-b2a822cbc42f)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/af8a8ffd-9b4f-4a95-820d-2e861187882a)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/b1f6c8d3-f12e-4d5a-a5e1-f148cb3138b6)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/1d861734-b217-45ed-a3ad-8b2e83abdec6)




### 2.2 First Optimization: Flutter Lints Usage
This optimizations is one of the recommended i the course slides. By including Flutter Lints, we guarantee that simple optimizations such as defining constant objects instead of dynamec objects are done during the coding stage. To use we add the library in the dependencies:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/ece13910-0706-4f30-beee-cb879093b6b7)    
Not optimized objects looks like:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/d1ee0285-f63d-48c7-af3c-9d73afc24be4)    
After adding const values to all the objects needed, the optimizations in terms of memory usage is significant, with an improvement of 3,2MB. This can be appreciated in the following image:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/4bf93a74-151b-4361-82d2-5c2d18c68bef)    

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/c1f04a88-7954-412c-83f0-835090b30345)

### 2.3 Second optimization: Avoiding Overdrawing  
After been used for many tests, the code in the main menu corresponds to the last version that was useful for the other features, without taking into account possible overdrawing problems. These kind of problems were present there, as you can see in the image:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/3cc5ffdd-b8e0-4487-869c-f7a7d58cbded)  
This image was taken using the GPU debug mode of the phone, in which, as stated in the slides of the course, the red color stated that the view has more than 4 overdrawn elements. but, why is this happening? in the code, we have the problem that many kind of objects are painted one over the other. The problem relis in the fact that the main menu was appearing over a Google Maps widget, which make the main menu the only one with overdrawing problems. Starting with an unnecessary GestureDetector, some containers, stack, columns and rows with no organization creates that problem, as can be seen in the snippet of code:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/d18b761f-b455-4cb0-8920-8867f546c651)  
In consequence, the optimization implies that the app should only paint the necessary objects. After running some test, Using the Widget  SingleChildScrollView was enough to the buttons to be painted well in the screen. We also use a container to organize the buttons.  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/eaeaee33-a3ab-4682-ac5f-b23bf5c127ec)  
After doing all of that, the main menu has a wonderful blue color in the GPU debugger that means only 1 object painted at the time:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/13e83a9a-2919-4006-92fb-656794f1e8d8)  
### 2.3 Third optimization: Eliminating Not Used Resources:
After 4 Sprints, there were files of code that were not actually used in the app, but there were loaded to the phont the moment we run the app. In consequence, and putting in practice the 11th optimization recommendation, we delete all the elements that were not used in the app. For example, to implement the functionality of the app map, we do several attemps we code remaining, as can be seen:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/a9fffc69-76bc-4475-8845-b69eda20d8b0)
So, we delete all those files. Given that the instruction is to show snippets of code, some of the code deleted is shown as follows:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/eecbaef0-379a-46bc-85bb-8b82525c1c90)
  
After eliminating all those classes, the optimizations in terms of memory usage is significant, with an improvement of 1,3MB. This can be appreciated in the following image:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/22659df7-a797-42eb-abc6-dde2d4cf6c25)

### 2.5. Minimizing tha size of the apk.
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/32e89824-ef98-48ef-976d-73ef1120041a)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/debed3de-7ced-4bde-b56f-cfdf36765a64)  
After eliminating unnecesary snippets of codes and files, we achieve an improvement of 0,1MB, as can be seen:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/cfffa233-9d7e-4b36-aa24-613a9843e478)


## 3. Business questions relevant to the sprint 💼 

### 1.  What are the tutors most searched for by users?
To answer this question is important to say that is necessary to know exactly ho many people call or contect each of the tutors, thats why we put counters on them so that the complete information is in Firebase, as follows: 
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/d322ba3b-6c38-49ab-bdbe-776d74347148)

After that, we use the API Key for web apps made in Firebase to display a bar chart of those interaction in a web page, as follows:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/eb3e81c8-4f8a-4843-9750-ee81eef83624)

And the final result is the following:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/19087249-62af-491c-b18b-a09f2b7731e1)
Finally, we also implement a view in the phone to be able to see this ranking:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/ad3b5e5e-0b2e-477a-a577-3a51a3dabb7f)




### 2. What is the distribution of people asking for lost items vs. people publishing found objects?
In order to implement this BQ was necessary to fully implement the functionality of lost property. That means creating different menus for things that are lost and things that were found. With that in mind, we create the necessary extra views and the extra collection in the database:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/9433a045-a40e-41f3-a7f2-cf427764b7e8)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/bbc31389-b0a1-4702-bf28-004e33dd9ebf)
  


In consequence, the way to produce more value out of this question is by counting the elements on each of the collections of the database:

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/ee93dd8d-6933-4176-8a00-ea5285c23869)
    
But, how to show the information? We tought that showing a pie chart could be useful to understand the usage of the both sections, so we code a web app to display the info, the code of the app can be found in the repository, but is also show here:
First, we create the app with npm and get the credentials:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/1433531e-db7d-4019-b106-5f5472ee10f2)

Finally we display the information
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/9bd4e133-d5a1-4da4-b420-fe18f5e9783f)
  
And in the browsers it looks like this:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/dbd0297c-e5f7-41ec-bc9b-41496f670996)



### 3. What kind of events are the most selected by users?
To answer this question is important to say that is necessary to know exactly ho many people interact with each event objesct, thats why we put counters on them so that the complete informatiion is in Firebase, as follows, 
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/8c0e8c7d-281e-4c41-862e-e073e3678832)
After that, we use tha API Key for web apps made in Firebase to display a bar chart of those interaction in a web page, as follows:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/2a7e7a04-f378-4a1c-a937-b643f9300bbb)
And the final result is the following:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/1eb2c358-4eab-478b-a1b9-77e246296c2c)


### 4. How many users return to the app within a week of their initial download?
Of the current cohort of 20 users who downloaded (apk) the app, 6 users returned to the app a week after their initial download. This indicates a one-week retention rate of 30%.

This was calculated using multiple choice questions for the 20 users, where we asked them if they were using the app over the days.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/d5d95317-5d54-4513-9898-a03090201a3d)
The line graph above visualizes the user retention over a week after initial download. As the graph indicates, there is a downward trend in the number of users returning to the app with each subsequent day. By day 7, the retention is at 6 users, equating to a 30% retention rate from the original 20 users. 

## 4. New Features
### 4.1 New way to Login: Phone Number
In the second Sprint, the only way to access the app was by making the email login. Later, in the second Sprint we implement the Google Login. For this sprint, we implement login with phone. Here are some things that needs to be stated: Phone authentication works as A2P in uniandes accounts when it was first implemented. It is optional for the user, not all accounts has the phone login activated. to activate it, it is necessary to register with the phone. In consequence, it was necessary to create new views for this implementation, also taking into account that the phone numbers are confirmed by sending a SMS code:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/15727e86-79c7-4edd-8437-0d4aaa2b4e2a)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/2252461e-faf4-4451-ab76-51ba0cbcd761)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/73249eb3-fc1b-4612-a78c-9bae7bb8dadc)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/ae4c63da-1d97-4901-b49f-9f2f5d967050)  
It may seems like the process is even longer. That is the case just for the register. After that, login with the phone number is faster, using the button and the same views shown:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/526988e2-6a00-40ce-b5d7-10e0a4b1f638)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/f8d9a767-8f72-4c57-9974-c656d656cca1)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/04acae97-992e-44ea-9651-57e34c076ed4)

#### 4.1.1 QA #1: Concurrency/ Multithreading: Async Functions Usage

In the process of verifying the phone number, the generation of the SMS can be made without taking into account the rest of the current processes of the app. That said, it is not necessary to wait for something in the app to happen to do the SMS generation.All the things mentions concludes in the usage of ASYNC functions in the feature, as shown:

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/cfa64548-efdc-48c4-a1df-57806a770585)
  
#### 4.1.2 QA #2: Eventual Connectivity
The connectivity management techniques in my application focused on keeping users informed about internet connectivity through signs or banners indicating deficiencies and possible disruptions in the correct visualization of content.
These techniques were designed to visually signal users about any connectivity issues that could impact the proper display of content. I implemented banners or messages that appeared when inadequate connectivity was detected. These visual alerts notified users about potential problems such as slow, intermittent, or complete absence of internet connectivity, alerting them that content visualization might be affected.
Beyond just alerting about connectivity problems, these signs provided information on potential solutions or actions users could take to improve their connection. This guidance might include checking network settings, switching to a more stable network, or trying again later when the connection is more reliable.
This proactive communication strategy aimed not only to inform users about the current connection status but also to guide them on how to handle the situation to enhance their experience within the application.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/9eae0b3a-704a-4487-ad76-e374140541f1)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/00cdfbcf-2212-421f-ba28-0b682ab99b77)


### 4.2 New Maps implementation: Waze integration:
In the last Sprints, the Map functionality consists in a Google Map plugin with a searcher. Now, we understand that this kind of map can be not as useful as we want. Specificly, for the case of newcomers, it could be possible that the results from the search where not what they wanted, or maybe they dont knoew the name of a specific building. That's why we decide to make a interactive map that allows the users to see in photos how each of the buildings are in photos and where are them. So, when the user decide which building needs to visitt the app gets him to the best route to get there according to Waze, an external service. That way, we consume the 2 best maps providers.  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/3a0982c3-0e9e-4727-ba3c-d116ded93419)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/e5d9cc75-f171-43b0-bda8-6e0d114942b3)


#### 4.2.1 QA #1: Cache Management:

In terms of cache, in this function it is particularly necessary to take care about the ways of spending it. One way to handle the usage of cache is by minimizing the consumption of it in images. But, how can we do that? We use the dependeny cache_manager and a function to transform the network heavy pictures into bytes files, that keeps the usage of cache beyond the normal waste, as can be seen:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/cccaecd5-e157-4422-a2a0-4bd8b9d4b079)  

#### 4.2.2 QA #2: Eventual Connectivity
The connectivity management techniques in my application focused on keeping users informed about internet connectivity through signs or banners indicating deficiencies and possible disruptions in the correct visualization of content.
These techniques were designed to visually signal users about any connectivity issues that could impact the proper display of content. I implemented banners or messages that appeared when inadequate connectivity was detected. These visual alerts notified users about potential problems such as slow, intermittent, or complete absence of internet connectivity, alerting them that content visualization might be affected.
Beyond just alerting about connectivity problems, these signs provided information on potential solutions or actions users could take to improve their connection. This guidance might include checking network settings, switching to a more stable network, or trying again later when the connection is more reliable.
This proactive communication strategy aimed not only to inform users about the current connection status but also to guide them on how to handle the situation to enhance their experience within the application.  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/abbb7fa7-b205-428b-b660-ab5e1dd85207)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/13dbf074-4f89-4f2d-a85b-6c3ba6493407)  


### 4.3 Ranking of the most visited events:
In order to give better recommendations to the users, we need to know which are the favorite events for them, and show also that information in the app. In consequence, we consider as necessary to measure how many times the users interact with each of the events shown in the feature. TO get to that goal, we need to count each of the taps done on each element. 
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/cf300b91-8f71-444f-95b4-43a86e73030c)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/2428b9fd-a8ad-4cee-a8cd-5bf8ffe98893)  
To stimulate touching the elements, wecode a simple UI with the details of the event  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/85fbfe63-7258-4b2a-a0ff-b48578c7d8aa)

#### 4.3.1 QA #1: Concurrency/Multithreading: Futures Usage
We cant know how many events may happen at once in the campus so it is not easy for us to know how many objects are going to be displayed. With tha in mind, we need to mana the the objects were displayed the moment they were ready without blocking the app. But, How can we do that? We handle the info with asynchronous functions htat works as a future. That means they will work and displyed the moment the processot is empty, and get to the view sorted, as follows:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/33ce6f4e-d052-4dde-9c47-918f2bc6d4b4)

#### 4.3.2 QA #2: Eventual Connectivity
The connectivity management techniques in my application focused on keeping users informed about internet connectivity through signs or banners indicating deficiencies and possible disruptions in the correct visualization of content.
These techniques were designed to visually signal users about any connectivity issues that could impact the proper display of content. I implemented banners or messages that appeared when inadequate connectivity was detected. These visual alerts notified users about potential problems such as slow, intermittent, or complete absence of internet connectivity, alerting them that content visualization might be affected.
Beyond just alerting about connectivity problems, these signs provided information on potential solutions or actions users could take to improve their connection. This guidance might include checking network settings, switching to a more stable network, or trying again later when the connection is more reliable.
This proactive communication strategy aimed not only to inform users about the current connection status but also to guide them on how to handle the situation to enhance their experience within the application.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/5776afaa-480b-40b4-ba29-2d21018c97a3)  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/da634234-0bf4-4b08-ab58-01b428d5fc2e)

#### 4.3.3. Cache Management: Cache_Network_Image
The cache strategy relies on utilizing the CacheNetworkImage library, which effectively caches the image if an internet connection is available. However, in the absence of internet connectivity, it resorts to searching for the resource in the device's RAM. As a last resort, if neither internet access nor a cached version in RAM is available, it displays a generic photo stored in the device's ROM.

This approach optimizes image loading by first attempting to cache the image when online, ensuring quicker access and reduced loading times for subsequent requests. In scenarios where connectivity isn’t present, the library attempts to retrieve the image from the device's RAM, providing a seamless experience even when offline but with cached resources available.

In situations where both internet access and cached resources in RAM aren’t accessible, a fallback generic photo stored in the device's ROM serves as a fail-safe, ensuring that users still receive a visual representation even under adverse conditions. This multi-tiered cache strategy aims to enhance user experience by prioritizing faster access, maintaining functionality in offline scenarios, and ensuring visual continuity in the absence of resources.
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/941c3d95-3c75-4e82-9ebd-e9785f1c5934)




### 4.4 Found property
As stated in the beginning of the wiki, we complemented the feature of lost property with a similar feature that allows the users to publich the things they are looking for. With that in mind, we made a new collection in the DB with the same structure as Lost Property, and we design a new GUI to display the elements shown on it, as we can see:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/cd1cd8ca-508c-4578-9256-d0ee22640a51)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/8962e91f-74fd-4429-8117-97228ed9270e)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/2214906f-10f6-42ec-b759-b554564b1271)
  
#### 4.4.1 QA #1: Local Storage

We implement the Local Storage to handle specific Connectivity issues. Since the Found Property feature has a form to creates the new objects, it was possible to lost connection in the middle of a fulfillment. Taking that into account, we create a local database to temporary store the elements created without connection. First, we need the sqflite dependency to create the relational database in the phone:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/877c3f9a-290d-4cbf-b32a-c067b569b3c1)  
Arter that, we define the table of the database with the same columns as the documents in firebase:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/5c257572-8e68-4bb4-81d8-aedb853427ed)
since we have that done, we change the form to fill the local database when needed. For that, we use the Visibility Widgets:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/c78712ef-06c6-455d-8805-db1d97620985)
  
#### 4.4.2 QA #2: Eventual Connectivity
The connectivity management techniques in my application focused on keeping users informed about internet connectivity through signs or banners indicating deficiencies and possible disruptions in the correct visualization of content.
These techniques were designed to visually signal users about any connectivity issues that could impact the proper display of content. I implemented banners or messages that appeared when inadequate connectivity was detected. These visual alerts notified users about potential problems such as slow, intermittent, or complete absence of internet connectivity, alerting them that content visualization might be affected.
Beyond just alerting about connectivity problems, these signs provided information on potential solutions or actions users could take to improve their connection. This guidance might include checking network settings, switching to a more stable network, or trying again later when the connection is more reliable.
This proactive communication strategy aimed not only to inform users about the current connection status but also to guide them on how to handle the situation to enhance their experience within the application.
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/6a4e3b8b-eea7-470c-9b1e-c0f9551e4a17)
#### 4.4.3. Cache Management: Cache_Network_Image
The cache strategy relies on utilizing the CacheNetworkImage library, which effectively caches the image if an internet connection is available. However, in the absence of internet connectivity, it resorts to searching for the resource in the device's RAM. As a last resort, if neither internet access nor a cached version in RAM is available, it displays a generic photo stored in the device's ROM.

This approach optimizes image loading by first attempting to cache the image when online, ensuring quicker access and reduced loading times for subsequent requests. In scenarios where connectivity isn’t present, the library attempts to retrieve the image from the device's RAM, providing a seamless experience even when offline but with cached resources available.

In situations where both internet access and cached resources in RAM aren’t accessible, a fallback generic photo stored in the device's ROM serves as a fail-safe, ensuring that users still receive a visual representation even under adverse conditions. This multi-tiered cache strategy aims to enhance user experience by prioritizing faster access, maintaining functionality in offline scenarios, and ensuring visual continuity in the absence of resources.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/35c1bd6a-331c-49b2-a583-dca342ebb4da)



### 4.5  Academic Content Submission System
**The Academic Content Submission System (ACSS)** is a new feature, designed to facilitate the uploading and management of academic materials, such as documents, exams, and quizzes, throughout a student's university journey.

#### **How It Works**

Students and faculty can upload academic content directly to the remote database linked with the repository. The system supports the file format .pdf

#### **Uploading Content**

To upload content, follow these steps:
1. Access the ACSS: Navigate to the 'Academic Content' section of the **Repository Homework**


![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/6e920fb5-8c29-4f88-a351-2600e54be144)


2.Upload File:
* Click on the 'Upload files' button.
* Drag and drop your files into the upload area or use the file explorer to select your documents.
      
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/f99ee5fc-4af9-41d3-b09b-67f600a4685e)

3. If you want to see a pdf, you must click the file and the app will show you the information.
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/2d9e1fe0-3116-44fa-b8d6-35d720d190a8)

#### 4.5.1 Local Storage:
We handle local storage by not showing the files unless they are downloaded in the phone, using the dependency for that, as can be seen:

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/e16d6f4d-ddfc-4d81-8f39-3bd13d2dd4b0)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/364070b6-afc6-477c-bd12-2c5fc0e88540)

#### 4.5.2 QA #2: Eventual Connectivity
The connectivity management techniques in my application focused on keeping users informed about internet connectivity through signs or banners indicating deficiencies and possible disruptions in the correct visualization of content.
These techniques were designed to visually signal users about any connectivity issues that could impact the proper display of content. I implemented banners or messages that appeared when inadequate connectivity was detected. These visual alerts notified users about potential problems such as slow, intermittent, or complete absence of internet connectivity, alerting them that content visualization might be affected.
Beyond just alerting about connectivity problems, these signs provided information on potential solutions or actions users could take to improve their connection. This guidance might include checking network settings, switching to a more stable network, or trying again later when the connection is more reliable.
This proactive communication strategy aimed not only to inform users about the current connection status but also to guide them on how to handle the situation to enhance their experience within the application.
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/f46ac763-55cf-4b11-b075-5a7c252e6aec)


## 5. VIEWS
### 5.1 RANKING FOR TUTORS
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/033e9f6d-940a-4291-9438-281e2307de1e)  
This view shows the ranking of the tutors, it can be found in the tutors feature.
### 5.2 RANKING FOR EVENTS:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/28f19b4c-86eb-4f1b-bad2-11142be3c9dc)  
This view shows the ranking of the tutors, it can be found in the events feature.
### 5.3 NEW MAPS VIEW:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/2ab13aa6-b307-4cae-9801-884f5a8e47ed)
Given that now we dont have the search bar, we implement cards and waze, the UI change completely from the previous Sprints
### 5.4 FOUND PROPERTY
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/462a2350-d571-4f01-9489-e1a4139c7bf8)  

A space for people to publish their lost belongings, broking the system of only publishing the things other people found.
### 5.5 & 5.6 WORKS REPOSITORY
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/430d6644-c875-4f7d-b5b3-587dc0c1ed09)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/95b2422e-5b05-40d2-88eb-9579f15d2dae)
  
Two views let the users interact with the different sources of information available in the app  
### 5.7 VERIFY NUMBER CREDENTIALS
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/bf6fe2a0-3b14-4e6c-8882-97b74768c9bd)  
An screen to put the SMS of confirmation of the phone number
 
### 5.8 DETAIL FOR EVENTS
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/22bfeea4-5fdd-4be2-8c1a-9f103564c8e2)

Extra view created to made of it a mechanism of counters to know the interactions of the users with the different events

## 6. FUNCTIONALITIES AND DETAILS OF EACH SPRINT UNTIL NOW
### 6.A. Features
#### SPRINT 2:
* First version of the Map: GoogleMaps widget with a search bar
* Pedometer[Walking Points]: First version not linked to backend
* Authentication Feature: First Login with email
* Main Menu: First Version
#### SPRINT 3:
* Coupons available for walking points: Connected to backend
* Ranking of User by Walking Points: First version linked to backend
* Authentication Feature: First Login with google
* Lost Property: First Version linked to a remote DB
* Events: First Version linked to a remote DB 
* Tutors: First Version linked to a remote DB
#### SPRINT 4: 
* New way to login: Phone
* New feature: Works Repository
* New Ranking available for the user in the events feature
* New Ranking available for the user in the tutors feature
* Found Property: Complementing the most exciting feature

### BQ'S
#### SPRINT 2
* [How long does it take for the user to specify the destination spot?](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/wiki/Sprint-2-%E2%80%90-Flutter#1-how-long-does-it-take-for-the-user-to-specify-the-destination-spot)
* [What are the favorite features of the users?](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/wiki/Sprint-2-%E2%80%90-Flutter#2-what-are-the-favorite-features-of-the-users)
* [How much time does it take to register in the app?](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/wiki/Sprint-2-%E2%80%90-Flutter#3-how-much-time-does-it-take-to-register-in-the-app)
* [How much time does it take to publish something?](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/wiki/Sprint-2-%E2%80%90-Flutter#4-how-much-time-does-it-take-to-publish-something)
#### SPRINT 3
* [What is the operating system of the devices on which the application is installed?](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/wiki/SPRINT-3#1-what-is-the-operating-system-of-the-devices-on-which-the-application-is-installed)
* [What is the average app usage time?](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/wiki/SPRINT-3#2-what-is-the-average-app-usage-time)
* [Which is the most used way to log in?](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/wiki/SPRINT-3#3-which-is-the-most-used-way-to-log-in)
* [How many coupons are claimed by users?](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/wiki/SPRINT-3#4-how-many-coupons-are-claimed-by-users)

 #### SPRINT 4:
* [What are the tutors most searched for by users?](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/wiki/Sprint-4#1--what-are-the-tutors-most-searched-for-by-users)
* [What is the distribution of people asking for lost items vs. people publishing found objects?](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/wiki/Sprint-4#2-what-is-the-distribution-of-people-asking-for-lost-items-vs-people-publishing-found-objects)
* [What kind of events are the most selected by users?](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/wiki/Sprint-4#3-what-kind-of-events-are-the-most-selected-by-users)
* [How many users return to the app within a week of their initial download?](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/wiki/Sprint-4#4-how-many-users-return-to-the-app-within-a-week-of-their-initial-download)

### EVENTUAL CONNECTIVITY STRATEGIES:
* Implementation of Temporal Databases for saving the informtion uploaded to the app when there is no internet
* Displaying banners to the users when the app changes the connectivity state or when it enter to a view without internet
* Usage of Visibility objects to change the displayed elements in  moments of struggle of internet
* Implementation of method to replace the network images with local default images when needed

### LOCAL STORAGE STRATEGIES:
* FOR WALKING POINTS: Since it does not have any complex or heavy objects such as photos, we keep a database with the last version available of the information in the internet
* FOR LOST & FOUND PROPERTY: Since it does waste space with images, we only have a temporary DB that releases its content as soon as possible
* FOR WORKS REPOSITORY: Files are to large to keep them in cache, so it is necessary to download them to visualize the content

### CONCURRENCY/MULTITHREADING
* Asynchronous functions usage: Especially when using the external services and in all the others cases when an activity can get done without waiting for anything to happen in the app
* Futures usage: Used specially for interactions with the Firebase database, Futures keeps it possible to do computing expensive operations and long operations. That said, the futures work, "as fast as they could" but they only work if the processor is not busy with come other stuff

### CACHING STRATEGIES
We handle the usage of cache by the manipulations of two dependencies in Flutter:
* Cache Manager: Used in the maps, gives the opportunity to optimize the space wasted by images. For that purpose, the library trnasforms the photos into byte files and change dimensions.
* Cache Network Image: Used in all the features with image storage and deployment. It give the programmer the opportunity to decide where did they get a photo from, and if saving it in cache or not

# Ethics component video:
https://www.youtube.com/watch?v=u50D10MVa0Q


## CORRECTIONS BUGS LAST SPRINT:
1. The guest mode takes the user to a map, but when they try to perform a functionality, it takes them to another login page: The guess mode was planned to run only the map, thats why all the other functions has a login between, However, given that is was not clear the usage of the map, we decided to change the map and eliminate the guess mode
2. When the user logs in with an incorrect username, they receive an unknown error message: That was a clear mistake from us, it was solved, as can be seen:  
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/ba7b187d-0cc9-4e07-9429-0e79008a4dff)  

 
3. The app does not allow scrolling down in some views when the orientation is set to horizontal: There was a mistake from us allowing the user to turn the phone, so for this sprint we blocked that
4. The "Create account" button on the second login view does not work: That was a bug, clearly,but we tought that maybe it could be useless a second create account button since the user just choose not to do it a seconds ago, so for this sprint we deleted it.
5. Google authentication shows an error message:for this Sprint we changed it for a completely functional phone login.
6. The forgot password section shows errors: We cant manage the problem, so we delete the option 
7. The guest mode map has the ML preselected, but it does not show it: Map was completely changed and imporve the response, now is connected to Waze.   8. The user cannot see what they are typing when they try to perform a search.
9. The search does not complete: Search is now available in lost property, the other ones were eliminated given that were not considered necessary 
10. The app does not show an error message when the user tries to sign up with incorrect information: We configure limits to the legth of ueser name and email.
11. The password is displayed without being hidden: that was for the sign up and we solve the problem 
12. The app displays a message that the password should be stronger, but it does not specify what the user should do to make it stronger: we dont think that is a bug, is almost common sense the ways to strenght a password
13. The length of the name or email address is not limited: Problem solved for this sprint 
14. The user cannot log out of the app after they have logged in: The button of logout is fixed 
15. There are no map functionalities after the user logs in, and they are directed to another login view: The Map functionality change completely, problem solved
16. The user cannot report a lost object because the photo does not load, and a lost object cannot be reported without a photo: The problem is that the image takes a little bit in load, so just wait for it[we also put a banner asking for that] 
17. The user cannot add a tutor without adding an image, but the app does not allow them to add an image: The problem is that the image takes a little bit in load, so just wait for it[we also put a banner asking for that] 
18. The user cannot edit their profile: We delete the option given that we dont find the problem :/ 
19. The number of steps increases by 1 every time the user enters the walking points section: That is the only way for the feature to work, so the bug remains the same this sprint
20. The "Back" button displays a message asking the user if they are sure they want to exit the view, but pressing the button again exits the app: We dont find this issue, if you come accross with it again please let us know where.
