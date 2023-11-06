Sprint 3 - Flutter team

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
But, how to show the information? We tought that showing a bar chart could be useful to understand the usage of the coupons, so we code a web app to display the info, the code of the app can be found in the repository, but is also show here:
First, we create the app with npm and get the credentials:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/2209faee-8f86-4eef-bba1-f3267a83f159)
Finally we display the information
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/34dbc168-8322-4080-8455-adcadfd0cb9b)  
And in the browsers it looks like this:
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/d9a0733c-c7b5-49ab-9d4b-7888e0c22937)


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

