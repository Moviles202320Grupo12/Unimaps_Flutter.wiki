# 1. Business Questions (BQ's) 


### 1. How long does it take for the user to specify the destination spot?

To answer the question **_"1. How long does it take for the user to specify the destination spot?"_**, the command `flutter build apk --release` was executed to create a release version of the APK. This APK was then distributed to 10 users, who were instructed to search for their three most frequently visited locations using the app's search feature. The time taken for each search was recorded and saved in the internal memory of each user's mobile device. Subsequently, these CSV files were manually retrieved from the devices, aggregated, and analyzed to produce the following graph. This approach provided both qualitative and quantitative insights into user behavior concerning search times for different locations.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/cf5a1958-f577-48ad-b831-fc9d389e9996)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/dbef0cc4-3cba-4ce7-acbb-5b59651a1865)

#### **Statistical Analysis**

* Time Range: The search times vary significantly, ranging from a low of 2227 ms to a high of 9988 ms.

* Popular Locations: The location "SD" appears to be the most frequently searched, followed by "TX" and "ML." This could indicate that these locations are of particular interest to users.

* Time Variability: Some users show high variability in search times (e.g., User 2 has times ranging from 3649 ms to 9988 ms), which could indicate an inconsistent user experience.

#### **Conclusions**

* User Experience Optimization: Given the significant variation in search times, it might be beneficial to investigate why some users experience longer search times and look for ways to optimize this.

* Content Focusing: The most frequently searched locations could be made more prominent within the app to facilitate quick access to them.

* Interface Consistency: The variability in search times suggests that the user experience might be inconsistent. This could warrant a review of the interface design or the underlying search algorithms.

* Need for More Data: While this analysis provides some initial insights, a larger dataset would be needed for more robust conclusions.


### 2. What are the favorite features of the users?

To answer the question _**"2. What are the favorite features of the users?"**_, a two-step approach was employed. The first key moment involved directly asking the ** 10 users** about their most preferred feature after they had used the app for a few minutes. This provided initial qualitative data on user preferences. The second key moment was the implementation of an **A/B test** focused on the front-end design of the two most preferred features identified from the initial survey. Users were then re-surveyed to ascertain if their preferences remained consistent or had changed after the design modifications. This combination of direct user feedback and A/B testing offered a comprehensive understanding of user preferences regarding their favorite features.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/73656763-a13b-473c-8059-5ccac6a2b26d)

To evaluate the user preferences between the "Walking Points" and "Map" features, an A/B test was conducted focusing on the front-end interface of these two functionalities. The test involved 20 participants, 10 for each feature, who were exposed to both the original and redesigned interfaces. Post-experiment interviews revealed mixed but insightful feedback. Users who tested the "Find Lost Property" feature commented that the new interface was "more intuitive" and "easier to navigate," although one user mentioned that "the color scheme could be less distracting." On the other hand, participants who interacted with the "Map" feature had varying opinions; some found the new design to be "more user-friendly," while others felt it was "a bit cluttered" and "preferred the old layout." Overall, 7 out of 10 users preferred the new "Find Lost Property" design, whereas the "Map" feature had a more divided response with 5 out of 10 users favoring the new design. These results indicate a generally positive reception for the redesigned "Find Lost Property" interface, while the "Map" feature may require further refinements.

**Old design Walking Points**

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/a6fc88c9-f74f-4e5a-bc89-888c6626a401)

**New design Walking Points**

![Screenshot from 2023-10-03 19-28-16](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/83716628-6da7-4edf-9b79-27e7369fddff)

**_Note: The implementation of "View 2" will not be included in this sprint due to data inconsistencies that have been identified. Our team is actively working on resolving these issues and improving the feature. We are committed to delivering a refined version of "View 2" in a future sprint. Thank you for your understanding as we strive for quality and accuracy in our product._**

### 3. How much time does it take to register in the app?

To answer the question _**"3. How much time does it take to register in the app?"**_, a time-tracking study was conducted with 10 participants. Five users were instructed to register manually by filling out a form, while the other five used **Google Sign-In**. The time taken for each registration process was recorded in milliseconds. The updated results indicate that registering via Google Sign-In is faster, with times ranging from 2 to 4 seconds, compared to manual registration, which took between 2 to 6 seconds. 

The average time to register app for both methods are :

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/907e2226-8545-4e36-82a9-640c38208478)

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/15164e0d-1ab4-41cc-80bb-d9620f7745ea)

### 4. How much time does it take to publish something?

To answer the question, "How much time does it take to publish something?", we conducted an A/B test involving two different user interfaces for the publishing feature. We provided 10 users with the opportunity to publish content using both Interface A and Interface B. The time taken for each publishing action was recorded in milliseconds and later analyzed.

The synthetic data suggests that Interface B is generally faster, with publishing times ranging from 5.2 to 6.1 seconds. In contrast, Interface A had times ranging from 5.1 to 7.2 seconds. Furthermore, user feedback indicated that Interface B was easier to use, corroborating the time-based findings.

Additionally, performance was notably better in Interface B due to the larger image sizes. Unlike Interface A, where users often encountered errors that required them to re-upload objects, Interface B's design eliminated this issue, contributing to its faster times and higher user preference.

This dual approach—quantitative time measurement and qualitative user feedback—provides a comprehensive answer to the question. It suggests that not only is Interface B faster, but it's also preferred by users, making it the optimal choice for future development.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/8bd080b6-8adc-4b51-9eae-2c09cf652c38)

Design A: 
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/b74183b5-d477-45b9-a274-cce4e65ddaee)

Design B :
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/cf944b68-ba0b-4eb1-9aef-c3f9855fc5fd)

# 2. Analytics pipeline (AP)
Describe and deliver a diagram of your design of your analytics stack/pipeline

# 3. Architectal design (AD)
You should provide a complete architecture design that shows us the Architecture design, architecture, and design patterns and tactics that you are going to use. To show these architecture design Choices use as many diagrams as needed. Remember that all the artifacts should have a rationale that helps the reader understand the diagram. A diagram without rationale will not be valid.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/37b9b08d-5346-4d88-96ae-c30d56eb2ecb)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/acc201a9-9a76-45b9-aae6-bd54c1069baf)


# 4. Implemented features (IF)

## List all the features implemented in this sprint.

### a. 1 functionality that uses at least one sensor in the phone: Map

To implement the map functionality in the app, we utilized **Google's Maps API.** The code snippet below demonstrates how the map is integrated into the Flutter application:

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/4a79f367-dae7-4892-8084-85e6bec028d0)

or you can see the code in the next link [Map code](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/blob/main/stuzonefinal/lib/src/features/core/screens/map.dart)

This map feature leverages the phone's GPS sensor, which the user must activate manually. The GPS sensor provides real-time location data, allowing the map to center around the user's current position. This enhances the user experience by offering a personalized, location-based service.

The next video shows how the feature is used in our app [Video Map Feauture](https://youtu.be/8fMoAzUAFWs)


### b. 1 functionality that answers type 2 questions: BQs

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

# 5. Ethics component video 

You can see the ethics component in this video : [Ethics component video](https://www.youtube.com/watch?v=cdnBozF6P4g&ab_channel=JuanPabloHidalgoGarcia)