## BQs

The business questions resolved for this sprint are:

**Type 2:**
* **Which are the closest businesses to the user?:** The list of the restaurants allows the user to locate the closest restaurants and send this data to the database.

**Type 3:**

* **Which is the most used feature by users?:** Each view has a stopwatch that counts the time that the user has opened the view. This data is sent to the database to find which is the most used feature.
* **Which is the least used feature by users?**: Each view has a stopwatch that counts the time that the user has opened the view. This data is sent to the database to find which is the most used feature.

**Type 4:**
* **What type of restaurants/markets are joining our app?**: Each restaurant that is stored in the database is categorized by some categories that describe the general facts of the restaurant. This allows us to analyze what type of restaurants/markets are joining our app.


## Analytics Pipeline (AP)

![AnalyticsPipeline drawio](https://github.com/user-attachments/assets/f2a5ea42-0665-4dec-aa23-576c0ec65edc)

We show the design of our Analytics Pipeline divided by layers and an explanation of the data we will take into consideration for the attaining of information, processing and presentation to display data insights about it.

## Architectural Design (AD) implementation  and  Argument
![Deploy drawio](https://github.com/user-attachments/assets/99813d8d-7463-4289-86fb-b70a618db6c1)

5 pa las 12 Architecture


MVVM Pattern
View Layer
* UI Components: Buttons, lists, text fields, images.
    * Visual elements for user interaction, displaying data like food offers and capturing user inputs.
* Event Handlers: onClick(), onSubmit().
    * Respond to user actions and notify the ViewModel of events like button clicks or form submissions.

ViewModel Layer
* Observable Properties: Offers, user profiles.
    * Hold data that the View binds to; updates automatically reflect in the UI.
* Commands: refreshOffers(), placeOrder().
    * Handle user-initiated actions, invoking Model operations and updating observable properties.
* State Management: Loading and error states.
    * Manage UI feedback by indicating processes like data fetching or displaying error messages.

Model Layer
* Business Logic: Filtering offers, calculating prices.
    * Process data according to business rules before it's used by the ViewModel.
* Repositories:
    * Pattern Applied: Repository Pattern.
    * Abstract data access, interfacing with APIs or databases to fetch and update data without exposing data source details.

API Gateway
* Pattern Applied: Facade Pattern.
* Serves as a single entry point for client requests, simplifying interactions with multiple backend services (Authentication, Order, Restaurant, Notification).

Backend Services

Authentication Service
* Pattern Applied: Singleton Pattern.
* Manages user authentication and session management, ensuring a single, consistent authentication point throughout the application.

Order Service
* Patterns Applied: Repository and Factory Patterns.
    * Repository Pattern: Abstracts data access for orders.
    * Factory Pattern: Dynamically creates different types of order objects (e.g., pickup, delivery).
* Handles all order-related operations, including creation, updating, and retrieval.

Restaurant Service
* Patterns Applied: Repository and Factory Patterns.
    * Repository Pattern: Manages data access for restaurants and offers.
    * Factory Pattern: Creates FoodOffer objects based on criteria like restaurant type.
* Manages restaurant data and available food offers.

Notification Service
* Pattern Applied: Observer Pattern.
* Observes events within backend services (like new offers or order updates) and notifies subscribed users via push notifications, ensuring real-time updates.

Data Source

SQL Database
* Stores structured data such as user profiles, orders, and restaurant information.
* Accessed Via: Repository Pattern in backend services to abstract and manage database interactions.

Media Assets
* Stores images and media files used in the application (e.g., food images, restaurant logos).
* Backend services handle media uploads and retrievals, providing media content to the mobile client.

Patterns Applied
* MVVM organizes the client-side architecture, enhancing maintainability and scalability.
* Facade Pattern in the API Gateway simplifies client-backend communication.
* Singleton Pattern ensures consistent authentication handling.
* Repository and Factory Patterns in backend services promote clean code and flexibility.
* Observer Pattern in the Notification Service enhances user experience with real-time updates

## Implemented Features (IF)
* Authentication via FirebaseAuth Package 

![image](https://github.com/user-attachments/assets/4198ebbe-7833-4f21-a138-366eb7dc5401)
* In Android:
<img src="https://github.com/user-attachments/assets/da179e2f-b614-49d1-965c-27197acffaad" width="400">


* Listing the closest restaurants using the coordinates of the user (Context Aware) (Type 2 Question) (External-Services)


![image](https://github.com/user-attachments/assets/b647d1da-b2e4-401b-9828-9e2cd46bf374)
* In Android:
<img src="https://github.com/user-attachments/assets/e070de08-1f96-401b-bebb-dd32caa029e0" width="400">



* Displaying a map that shows where are the restaurants localized around the user (Sensor) (Smart Feature) (External-Services)


![image](https://github.com/user-attachments/assets/d1e13103-170b-47c8-82f5-6731e1a2143c)

*The app consumes the data from a backend created with Flask from a simple JSON tree file.


![image](https://github.com/user-attachments/assets/3375a8c1-4ce0-4886-b04d-f8f750786eda)

* In Android:
![image](https://github.com/user-attachments/assets/76d48d60-1fa6-424f-92ca-d8cd058d42f2)
<img src="https://github.com/user-attachments/assets/c6b7f69b-4a26-49dd-bc33-ddb48cdc818a" width="400">



## Ethics component

[Youtube Video of the ethics component](https://youtu.be/4cVLHS4HI4A)