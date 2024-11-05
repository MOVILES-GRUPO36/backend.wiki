# Features
* **Map View with Restaurant Annotations**  
  <img width="318" alt="Map View with restaurant annotations" src="https://github.com/user-attachments/assets/49d02416-b4bf-49b7-94e9-dc191b9a12ed">

* **Restaurant Detail View**  
  <img width="318" alt="Restaurant Detail View" src="https://github.com/user-attachments/assets/11b71b8d-da91-4838-b993-e949c5dda32a">

* **Edit Restaurant Products**  
  <img width="318" alt="Edit Restaurant Products" src="https://github.com/user-attachments/assets/e133d419-f92c-44f5-8108-70c118b93a69">

* **Add New Product**  
  <img width="318" alt="Add new Product" src="https://github.com/user-attachments/assets/54096fcd-ebed-4a45-9757-1f3b135105d0">

* **Payment Methods View**  
  <img width="318" alt="Payment Methods View" src="https://github.com/user-attachments/assets/f3b27a55-7f35-48f6-8eb5-4bdf0459d715">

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


# Business Questions
**Type 2:**

At what time of the day is it most likely to find the most products available? **(Juan Montenegro)**

<img width="947" alt="Screenshot 2024-11-04 at 20 14 19" src="https://github.com/user-attachments/assets/109e6519-2895-409f-b44f-b6b67002ad2e">

---

**Type 4:**

What are the most popular products amongst users? **(Sebastian Gaona)**

BQ Picture: 

<img width="339" alt="Screenshot 2024-11-04 at 9 21 17 PM" src="https://github.com/user-attachments/assets/392b32eb-ab5d-4f2a-b30b-f7a3ee09f874">


---

What type of restaurants/markets are joining our app? **(Santiago Rappy)**

BQ Picture: 
![image](https://github.com/user-attachments/assets/7a0903c6-8b62-4ce4-ab5d-f3c14557de85)

# Design solutions with eventual connectivity strategies and argue your  choices

In designing the order management system, we prioritized resilience in connectivity to ensure users can view past orders and place new ones even during network interruptions. When a connection is lost, users can still access previously created orders from local storage, providing continuity and improving the user experience. Additionally, users can place new orders that will be temporarily stored locally and automatically synced with the backend once connectivity is restored. This approach minimizes disruptions, enhances data integrity by preventing order loss, and ensures a seamless experience, even in challenging network environments. By implementing this solution, we increase the system’s reliability and maintain user trust, as they can interact with the app without needing a constant connection.

This decision is justified by the need to handle intermittent connectivity gracefully, which is common in mobile applications. Local storage not only offers a fallback mechanism but also reduces user frustration by allowing essential operations to continue offline. Furthermore, synchronizing data when the connection is reestablished prevents data loss, supports efficient data management, and enhances the overall performance of the app by reducing reliance on constant network access. This approach aligns with best practices for mobile application development, where connectivity can vary, ensuring the app remains functional in diverse user scenarios.

# Strategies implemented

Connectivity Strategies:

* The strategy for eventual connectivity ensures that users can continue viewing and creating orders offline. Orders placed while offline are stored locally and automatically synchronized with the backend once the connection is restored, maintaining a seamless experience. (SG)

Local Storage Strategies:

* Orders are saved in JSON format within the phone’s local storage. This allows quick access to the order code in case of connection loss, ensuring that users can claim their orders even offline. (SG)

Multithreading Strategies:

* Utilize Grand Central Dispatch (GCD) to handle multithreading, where time monitoring and alerts for upcoming orders are managed on a background thread. All backend fetch operations are performed asynchronously via GCD, enhancing app responsiveness and ensuring smooth data updates without impacting the user interface (SG)

Catching: 
??????
