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

For the analytics stack/pipeline, various decisions were made, and by following different steps, we could gather data for solving the different bussiness questions that we implemented in the application. Here is the diagram of how this works:
![driagram1](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/69768847/82c7c944-7702-4406-8a50-a2ae5873dd9a)

The process starts with gathering raw data from various sources. For our application we had sensor data, and timer data for how the users interacted with the app. Data was collected in real-time for the different BQ's, and by collecting all these data we could carry on with the process.

Once collected, raw data needs to be structured before it can be transformed and analyzed effectively. So by grouping all the data we could analyze it in a exceptional way.

Now with all the structured data, we can analyze it, and make different assumptions of how is the user interacting with our application.

The insights derived from data analysis are visualized using charts, graphs, dashboards, and other visual representations Visualization is crucial for communicating complex data findings. 

Insights derived from data analysis and visualization are used to make informed decisions, optimize processes, improve products, enhance user experience, and guide business strategies. This feedback loop ensures that organizations continually adapt and improve based on data-driven insights. It is crucial for the further development of our mobile application, for use the data as a tool for improvement of features, and by this improving user experience.

Now with the feedback and the decisions taken, we can improve the app's features and try to make the interface as user friendly and efficient as possible. Then we repeat the same process and gather the needed data again.

Well-implemented analytics stack/pipeline is crucial for us to make data-driven decisions, optimize operations, and improve features. It transforms raw data into valuable insights, providing a clear and comprehensive view of an organization's performance and its customers' behaviors and preferences.

# 3. Architectal design (AD)
The development team opted for an event-based architecture style while creating the application due to its inherent suitability for handling user interactions and touch events, which serve as triggers to initiate various actions and functionalities within the application. This approach is widely recognized for its ability to provide responsive and interactive user experiences.

In an event-based architecture, the central idea revolves around events, which can be user actions like button clicks, screen touches, or system-generated events like notifications or data updates. These events are at the core of how the application operates. Whenever a user interacts with the app, such as tapping on a button, swiping a screen, or performing any other touch-based action, it generates an event.

These events are then captured, processed, and dispatched to appropriate event handlers or listeners within the application. Each event handler is responsible for executing specific actions or functions in response to the event. This design allows for a highly modular and responsive structure, as events are decoupled from the main application logic, enabling developers to add or modify features without disrupting the entire system.

Moreover, the architecture model chosen for this application is the Model-View-Controller (MVC) pattern. The MVC pattern is a well-established design paradigm that promotes a clear separation of concerns within the application's codebase.

In the context of MVC:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/b9f6f00f-a08d-4fa5-a871-c80b8f48c68d)


1. **Model**: Represents the application's data and logic. It manages data retrieval, storage, and manipulation. In the event-based architecture, the model might handle data updates triggered by user interactions or external events.

2. **View**: Represents the user interface (UI) and the presentation layer. It is responsible for rendering the data to the user and displaying the app's interface. In an event-driven application, the view updates based on changes in the model's data and user-triggered events.

3. **Controller**: Acts as an intermediary between the model and the view. It handles user input and translates it into commands for the model or view. In an event-based architecture, controllers often manage event listeners, capturing user actions and invoking the appropriate methods in the model or updating the view accordingly.

By adhering to the MVC architecture, the application ensures that each component has its distinct role and responsibility, which enhances code maintainability and scalability. In this context, events serve as the bridge between the user's interactions and the application's core components, allowing for a seamless and organized flow of data and actions within the app. This combination of event-based architecture and MVC model promotes a robust, responsive, and modular structure, making the application both user-friendly and developer-friendly.

You should provide a complete architecture design that shows us the Architecture design, architecture, and design patterns and tactics that you are going to use. To show these architecture design Choices use as many diagrams as needed. Remember that all the artifacts should have a rationale that helps the reader understand the diagram. A diagram without rationale will not be valid.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/37b9b08d-5346-4d88-96ae-c30d56eb2ecb)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/acc201a9-9a76-45b9-aae6-bd54c1069baf)
### Design Patterns
#### ABSTRACT FACTORY:
We have implemented the Abstract Factory design pattern in my application to streamline and simplify the creation of the most commonly used widgets. The Abstract Factory pattern is a creational design pattern that provides an interface for creating related families of objects without specifying their concrete classes. This allows for a more flexible and modular approach to widget creation in the app.

In the context of my application, the Abstract Factory pattern serves as a high-level interface for creating various types of widgets, such as buttons, text fields, labels, and other UI elements. By using this pattern, I can ensure that all widgets created by the factory are consistent and adhere to a unified design and behavior.

The Abstract Factory pattern is particularly beneficial when there are multiple families of related widgets or when the application needs to support different themes or styles. Instead of hardcoding widget creation logic throughout the application, I can rely on the Abstract Factory to provide the appropriate widgets based on the selected theme or other configuration settings.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/05c78ca6-34a0-4cee-94c5-f073ae7496f1)


Furthermore, this design pattern enhances the maintainability and scalability of the application. If I need to introduce new types of widgets or make changes to the existing ones, I can do so by extending or modifying the concrete factories without affecting the rest of the application code. This promotes code reusability and separation of concerns



#### COMPOSITE PATTERN

In addition to employing the Abstract Factory design pattern for widget creation, we have also integrated the Composite design pattern into our Flutter application's architecture. The Composite pattern enables us to construct complex widgets by composing them from simpler ones, creating a tree-like structure that aligns with the principles of the Composite pattern.

In this context, the Flutter widgets are considered composite objects that can be composed of other types of objects known as "child" widgets. This hierarchical composition allows us to build intricate and nested user interfaces efficiently. The structure of a Flutter widget tree closely follows the tree structure proposed by the Composite pattern.

Here's how the Composite pattern enhances our Flutter application's design:

1. **Hierarchical Structure**: The Composite pattern encourages the creation of a hierarchical structure where widgets can be composed of child widgets. This reflects the natural hierarchy present in user interfaces, where complex UI elements consist of simpler components.

2. **Uniform Interface**: Both individual widgets and composite widgets (those composed of child widgets) adhere to a uniform interface. This ensures that whether we are working with a leaf widget or a composite widget, the code for interacting with them remains consistent.

3. **Flexibility and Reusability**: By treating widgets as composites, we can reuse and nest widgets more easily. This promotes code reusability and simplifies the process of building complex user interfaces from smaller, reusable components.

4. **Traversal and Manipulation**: The Composite pattern allows us to traverse and manipulate the entire widget tree effortlessly. This is particularly valuable when implementing operations like rendering, layout, or handling user interactions at different levels of the widget hierarchy.
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/86920026-7242-4d54-a239-bcc0c8dd5cd4)

By combining the Abstract Factory pattern for widget creation with the Composite pattern for structuring our Flutter widget tree, we achieve a powerful and flexible architecture. This approach not only simplifies the creation and management of widgets but also ensures that our application can efficiently handle the intricacies of user interface design while maintaining a clear and organized codebase.


# 4. Implemented features (IF)

## List all the features implemented in this sprint.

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

# 5. Ethics component video 

You can see the ethics component in this video : [Ethics component video](https://www.youtube.com/watch?v=cdnBozF6P4g&ab_channel=JuanPabloHidalgoGarcia)

# 6 Individual Process Competences

We use the [Milestones](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/milestones) to create, delete and update the different issues. Also this is the tree diagram for our repository

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/82a7472e-8750-4df0-9b35-faa63e123567)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/9311c46a-1a41-43ec-aacb-9e01fa6192da)
