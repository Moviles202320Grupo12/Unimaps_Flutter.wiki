## [Max 10 points] Propose and justify the value proposition of your app basing on
your implemented features, implemented business questions, proposed revenue
model, and collected data.

## [Max 40 points] Design, implement and justify micro-optimization strategies within
the app. For this you have to first evaluate the performance using the profiling tool
before the micro-optimization implementation, then implement the optimization,
finally use the profiling tool again to test the modified features.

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
