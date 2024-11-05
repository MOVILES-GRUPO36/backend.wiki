# IOS
## Features
* **Map View with Restaurant Annotations**  (JM)
  
<img width="318" alt="Map View with restaurant annotations" src="https://github.com/user-attachments/assets/49d02416-b4bf-49b7-94e9-dc191b9a12ed">

* **Restaurant Detail View**  (JM)
  
<img width="318" alt="Restaurant Detail View" src="https://github.com/user-attachments/assets/11b71b8d-da91-4838-b993-e949c5dda32a">

* **Edit Restaurant Products**  (JM)
  
<img width="318" alt="Edit Restaurant Products" src="https://github.com/user-attachments/assets/e133d419-f92c-44f5-8108-70c118b93a69">

* **Add New Product**  (JM)
  
<img width="318" alt="Add new Product" src="https://github.com/user-attachments/assets/54096fcd-ebed-4a45-9757-1f3b135105d0">

* **Payment Methods View**  (JM)
  
<img width="318" alt="Payment Methods View" src="https://github.com/user-attachments/assets/f3b27a55-7f35-48f6-8eb5-4bdf0459d715">

* **Offline Mode View** (JM)

![Screenshot 2024-11-04 at 23 18 45](https://github.com/user-attachments/assets/2f73b6ed-9bfa-449a-a37f-6f8b776c7282)


* **Profile View**  
  <img width="318" alt="Profile View" src="https://github.com/user-attachments/assets/800fa23e-ac03-4126-b37b-3ae2f15221ba">

* **Login View**  
  <img width="318" alt="Login View" src="https://github.com/user-attachments/assets/61f10408-722e-40e0-8042-248cb2ba5c72">

* **Register View**  
  <img width="318" alt="Register View" src="https://github.com/user-attachments/assets/a11c9ec3-05f2-41d0-abce-89785f6bbb8b">

* **Categories Search (SG)**  
  <img width="318" alt="Categories Search (SG)" src="https://github.com/user-attachments/assets/7d132c50-299f-4f93-91c2-8c7b9132651f">

* Orders List (SG)

<img width="331" alt="Screenshot 2024-11-04 at 8 56 31 PM" src="https://github.com/user-attachments/assets/48328a9c-0611-4d39-b7d2-811ca84683fa">

* Create order (SG)

<img width="330" alt="Screenshot 2024-11-04 at 8 57 02 PM" src="https://github.com/user-attachments/assets/4aaf520f-3a56-4a3a-a66c-f6fda17440e8">

* Restaurant Search (SG)

<img width="331" alt="Screenshot 2024-11-04 at 8 56 31 PM" src="https://github.com/user-attachments/assets/09736e7e-edac-4f98-a283-1f7eec0da0fa">

* Restaurants List (SG)

<img width="331" alt="Screenshot 2024-11-04 at 8 58 48 PM" src="https://github.com/user-attachments/assets/8f9973ec-de4c-4d1c-8c1a-0b19be4ebddd">


## Business Questions
**Type 2:**

At what time of the day is it most likely to find the most products available? **(Juan Montenegro)**

<img width="947" alt="Screenshot 2024-11-04 at 20 14 19" src="https://github.com/user-attachments/assets/109e6519-2895-409f-b44f-b6b67002ad2e">

---

**Type 4:**

What are the most popular products amongst users? **(Sebastian Gaona)**

BQ Picture: 

<img width="405" alt="Screenshot 2024-11-04 at 11 24 33 PM" src="https://github.com/user-attachments/assets/9a06faca-dab9-49a6-875d-87b293ae71fe">



---

What type of restaurants/markets are joining our app? **(Santiago Rappy)**

BQ Picture: 
![image](https://github.com/user-attachments/assets/7a0903c6-8b62-4ce4-ab5d-f3c14557de85)

## Design solutions with eventual connectivity strategies and argue your  choices

In designing the order management system, we prioritized resilience in connectivity to ensure users can view past orders and place new ones even during network interruptions. When a connection is lost, users can still access previously created orders from local storage, providing continuity and improving the user experience. Additionally, users can place new orders that will be temporarily stored locally and automatically synced with the backend once connectivity is restored. This approach minimizes disruptions, enhances data integrity by preventing order loss, and ensures a seamless experience, even in challenging network environments. By implementing this solution, we increase the system’s reliability and maintain user trust, as they can interact with the app without needing a constant connection.

This decision is justified by the need to handle intermittent connectivity gracefully, which is common in mobile applications. Local storage not only offers a fallback mechanism but also reduces user frustration by allowing essential operations to continue offline. Furthermore, synchronizing data when the connection is reestablished prevents data loss, supports efficient data management, and enhances the overall performance of the app by reducing reliance on constant network access. This approach aligns with best practices for mobile application development, where connectivity can vary, ensuring the app remains functional in diverse user scenarios.

## Strategies implemented

**Eventual Connectivity Strategies:**

* The strategy for eventual connectivity ensures that users can continue viewing and creating orders offline. Orders placed while offline are stored locally and automatically synchronized with the backend once the connection is restored, maintaining a seamless experience. (SG)

* In order to safeguard the functionality that can be utilized without an internet connection, we implement a view that oversees all the user-interactive features, ensuring the absence of any crashes or bugs. (JM)

* Since payment methods are stored locally, this view is protected and can be accessed from the offline mode view. The user is able to delete or add new payment methods without any difficulties. (JM)

**Local Storage Strategies:**

* Orders are saved in JSON format within the phone’s local storage. This allows quick access to the order code in case of connection loss, ensuring that users can claim their orders even offline. (SG)
* Credit Card information is saved on a JSON file in a not-administrator-users hidden folder that makes it really easy to keep the information of the payment methods of people locally and securely. (SR)
* User information saved in UserDefaults to keep the session open for the convenience of the user. A log out option was also implemented that deletes all the user data and allow the log in of other accounts in the app. (SR)


**Multithreading/Concurrency Strategies:**

* Utilize Grand Central Dispatch (GCD) to handle multithreading, where time monitoring and alerts for upcoming orders are managed on a background thread. (SG)

* All backend fetch operations are performed asynchronously via GCD, enhancing app responsiveness and ensuring smooth data updates without impacting the user interface (SG)

* Since most of the applications require connectivity, such as the map or creating a new order, it was crucial to actively monitor the device’s network connection. To ensure this, we implemented a background thread that continuously checks the connection to prevent failures and crashes. (JM)

* To ensure the security of payment method data, the authentication process takes control of the main thread at the moment of user authentication. This prevents the UI from building the view before authentication, thereby safeguarding sensitive information. (JM)

* Updating the cached images on the main thread is essential for smooth, reliable UI updates, as all UI-related changes must occur on the main thread in iOS. This prevents issues like visual glitches, crashes, or race conditions, ensuring that the data displayed in the interface remains synchronized with the app’s state. By limiting UI modifications to the main thread, we maintain data integrity and provide a responsive user experience. (JM)

**Caching strategies: **
* To optimize resource utilization and minimize unnecessary network requests, the images from restaurants were cached within the phone’s memory. This strategy eliminates the need for the app to repeatedly request images from the image server, thereby enhancing its performance. Additionally, the cached images are not required to be downloaded during the app’s initial view creation, reducing the computational burden and improving overall efficiency. (JM)

# Android

## Business Questions
I added a BQ type 3: Which is the least used feature by users? To implement it, I added a log event in each of the main features of the app (home, search and map, excluding profile). Every time a user taps a given feature, the event is sent to the Analytics service of Firebase.

<img src="https://github.com/user-attachments/assets/96b8effb-3ac7-4202-b75d-cdda8d815201" width="600">

## Multi-threading strategy
I added a coroutine in the map activity, so, everytime the activity is created, the coroutine is launched and this coroutine basically checks every 5 seconds if there is connection. If there is not, a toast message will appear indicating the device has no connection and a retry button will also appear allowing the user to retry and show the restaurant locations on the map. If the connection is restored the message and button dissapear.

<img src="https://github.com/user-attachments/assets/a691d98f-e312-49da-8e21-d332e5b656af" width="700">

## Eventual connectivity strategies

* First, as said just above, I manage connectivity issues in the map activity by informing the user there is connection and giving them the option to try again to pin nearby restaurants on the map

<img src="https://github.com/user-attachments/assets/0914b0c4-e3f5-4480-ac8f-50c348bad494" width="200">

* Second, if the user tries to register and has no connection, the app will show them a friendly message indicating the lack of connection. Instead of the default exception returned by Firebase.

<img src="https://github.com/user-attachments/assets/d731110a-3b7e-4300-9801-bd4c81796495" width="200">

* Third, if the user tries to login, the the app will show them a friendly message indicating the lack of connection. Instead of the default exception returned by Firebase. As the app redirects the user to the home page after every login, I figured there was no need to handle a connectivity issue because if the login is successful, the app will also retrieve the restaurants successfully.

<img src="https://github.com/user-attachments/assets/68bea6a3-c204-4bc4-adce-fd397c5c0c7b" width="200">

## Caching strategies

In the home activity, which shows the user the list of restaurants, I cache the restaurant's images as soon as they are retrieved from Firebase. I used Glide library for this. Caching the images means the next time the app retrieves the info from firebase, it doesn't have to download the URL's and display the images because they already are stored locally.

<img src="https://github.com/user-attachments/assets/187d0657-0d8a-41ec-8557-bd986a81f8e6" width="600">

# Ethical Component

[Ethical Video](https://youtu.be/9mbEsdoYxys)