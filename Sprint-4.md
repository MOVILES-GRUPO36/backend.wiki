## Deliverable Description

1. **Feature Implementation:**
   - If you haven’t done it yet, implement all the features from Sprint 2 and Sprint 3.
   - If you need to change or improve any feature based on the feedback you received during the oral exam, make sure to address it.

2. **Value Proposition: [Max 10 points]**
   - Propose and justify the value proposition of your app based on:
     - Implemented features
     - Business questions addressed
     - Proposed revenue model
     - Collected data
   - _(This will be evaluated in the Wiki)_

3. **Micro-Optimization Strategies: [Max 40 points]**
   - Design, implement, and justify micro-optimization strategies within the app.
   - Follow these steps:
     1. Evaluate the app's performance using the profiling tool *before* the micro-optimization implementation.
     2. Implement the optimization strategies.
     3. Re-test the modified features using the profiling tool to evaluate the impact.
   - _(This will be evaluated in the Wiki)_

***

# Fixes from past sprint:
- The `AddOrderView` was updated to ensure that users can only place orders with restaurants offering products currently available for purchase. Additionally, detailed product information was added, including price, weight, and, aligned with our green mission, the CO2 emissions saved by using our app. These enhancements make it easier for users to make informed decisions. The CO2 emissions calculation is now seamlessly integrated into the product creation process, allowing the app to dynamically determine emissions savings based on product categories.

<img src="https://github.com/user-attachments/assets/cbba23a2-14de-4869-b2c1-a49aedfde8f6" height="800" />

- A progress bar was implemented on the `LoginScreen` to provide users with real-time feedback during the login process. This addition ensures that users clearly understand when their login action is being processed, improving the overall user experience and reducing uncertainty.

<img src="https://github.com/user-attachments/assets/f0465ecb-a8f3-4ef3-930d-5ccdab23912e" height="800" />

# Value Proposition

1. Implemented Features

- A platform connecting food businesses with consumers to purchase unsold food at a reduced price, minimizing waste.
- Users can discover nearby stores and restaurants with available surplus food.
- Personalized alerts for users about available food deals matching their preferences.
- Displays environmental impact metrics for users, such as CO2 and financial savings.

2. Business Questions addressed.

	- For food sellers:
		- How can unsold food be monetized instead of wasted?
	- For buyers
		- How can the app make it easier for the user to understand the environmental significance of using the app?
		- Where can I find affordable, surplus food options nearby?
		-  Are there any available restaurants tailored to the user’s specific food preferences?
	- For 5 pa' las 12 and allies.
		- At what time of the day is it most likely to find the most products available? 
		- What are the most popular products amongst users?
		- What type of restaurants/markets are joining our app?
		- What are the peak times for order pickups, and how does demand vary during these periods?
		- What are the products that are being ordered the most by an user?


3. Collected data

- App usage patterns, purchase history (orders), personal information including name, surname, email and birthday. CO2 savings estimates based on food waste reduction. Location of businesses, surplus and inventory information of businesses (orders). 

# iOS

## Micro-optimization strategies
### Micro-Optimizations to `RestaurantViewModel`
For this view model, we observed that there were numerous strong references being overused, resulting in a significantly poor performance in the application. To address this issue, we implemented weak references for the ARC, enabling the collection and deletion of all the garbage and improving memory management.

#### Performance evaluation
![Screenshot 2024-12-02 at 23 40 11](https://github.com/user-attachments/assets/f295fa3d-31cd-4a10-9982-666cca171c8b)


#### Micro-optimization implementation

``` swift
    private func cacheRestaurantsData() {
        for i in 0..<restaurants.count {
            loadRestaurantImage(for: restaurants[i]) { [weak self] image in
                DispatchQueue.main.async {
                    self?.restaurants[i].cachedImage = image
                }
            }
        }
    }

    private func loadRestaurantImage(for restaurant: RestaurantModel, completion: @escaping (UIImage?) -> Void) {
        let cacheKey = restaurant.photo 

        if let cachedImage = imageCache.object(forKey: cacheKey as NSString) {
            completion(cachedImage)
            return
        }

        guard let imageURL = URL(string: restaurant.photo) else {
            print("URL de la imagen no válida para el restaurante: \(restaurant.name)")
            completion(nil)
            return
        }

        URLSession.shared.dataTask(with: imageURL) { [weak self] data, _, error in
            guard let self = self else { return }
            guard let data = data, let image = UIImage(data: data), error == nil else {
                print("Error al descargar imagen: \(error?.localizedDescription ?? "desconocido")")
                completion(nil)
                return
            }

            self.imageCache.setObject(image, forKey: cacheKey as NSString)
            completion(image)
        }.resume()
    }
    private func calculateDistances() {
        guard let userLocation = locationManager.lastLocation else {
            print("No se pudo obtener la ubicación del usuario")
            return
        }

        let userLatitude = userLocation.coordinate.latitude
        let userLongitude = userLocation.coordinate.longitude

        DispatchQueue.main.async { [weak self] in
            guard let self = self else { return }
            for i in 0..<self.restaurants.count {
                let restaurant = self.restaurants[i]
                let distance = self.haversineDistance(
                    lat1: userLatitude,
                    lon1: userLongitude,
                    lat2: restaurant.latitude,
                    lon2: restaurant.longitude
                )
                self.restaurants[i].distance = distance
            }
        }
    }

    func startDistanceUpdates() {
            distanceUpdateTimer = Timer.scheduledTimer(withTimeInterval: 30, repeats: true) { [weak self] _ in
                self?.updateDistances()
            }
        }

```

#### Performance evaluation after micro-optimizations

![Screenshot 2024-12-02 at 23 43 38](https://github.com/user-attachments/assets/9dd1dd06-e1dd-4f56-b67d-bb676dc15e56)



### Micro-Optimizations to `ProfileStatsView`

#### Performance evaluation

#### Micro-optimization implementation

By instantiating a DAO once and reusing it throughout the lifecycle of a view or component, we avoid the overhead of repeatedly creating new instances, which can be costly in terms of memory and processing time, especially when dealing with complex database or network operations.

```swift
    ...
    private var orderDAO = OrderDAO()
    private var productDAO = ProductDAO()
    ...
```
Reusing DAOs also ensures consistency in data access and prevents unnecessary reconnections or multiple fetches of the same data. It streamlines the codebase, reducing redundancy, and makes it easier to manage and maintain as the application grows. In a mobile app, where resources are limited, this optimization is crucial for keeping the app responsive and efficient.


We wrapped the stats cards (money saved, CO₂ saved, weight saved) inside a LazyVStack, which only renders items that are visible on the screen. This ensures better performance when dealing with large datasets.

```swift
    LazyVStack {
                StatCardView(
                    iconName: "banknote",
                    title: "Money invested this month saving the planet!",
                    value: String(format: "$%.2f", stats.moneySaved),
                    footer: nil
                )

                StatCardView(
                    iconName: "leaf.fill",
                    title: "CO₂ saved this month!",
                    value: String(format: "%.2f kg", stats.co2Saved),
                    footer: treesPlanted
                )

                StatCardView(
                    iconName: "fork.knife",
                    title: "Amount of food saved from waste this month!",
                    value: String(format: "%.2f kg", stats.weightSaved),
                    footer: nil
                )
            }
```
LazyVStack is a SwiftUI view that efficiently loads and displays only the visible items in a vertical stack, deferring the rendering of off-screen content until needed.

This is particularly useful when dealing with large datasets, as it helps reduce memory usage and improves scrolling performance by avoiding the loading of unnecessary views.

```swift
struct StatCardView: View {
    var iconName: String
    var title: String
    var value: String
    var footer: String?

    var body: some View {
        VStack {
            HStack {
                Image(systemName: iconName)
                    .resizable()
                    .frame(width: 30, height: 30)
                    .foregroundColor(Color.fernGreen)
                Text(title)
                    .font(.headline)
                    .fontWeight(.semibold)
                    .padding(.leading, 10)
            }
            .padding()
            Text(value)
                .font(.largeTitle)
                .fontWeight(.bold)
                .foregroundColor(Color.fernGreen)
                .padding(.top, 5)
            if let footerText = footer {
                Text(footerText)
                    .font(.subheadline)
                    .foregroundColor(.secondary)
                    .padding(.top, 2)
            }
        }
        .frame(maxWidth: .infinity)
        .padding()
        .background(Color.white)
        .cornerRadius(15)
        .shadow(radius: 5)
        .padding(.horizontal)
    }
}
```
This implementation promotes the Single Responsibility Principle, where each class or component has a clear, focused task, which makes the code more reusable and easier to debug. This separation of concerns improves both the performance and maintainability since we do not have to keep creating new components and can reuse one many times.


#### Performance evaluation after micro-optimizations


## New features

### Multi-threading strategy

- Finally it is possible to delete the business in `DeleteBusinessView`, this view makes use of a worker thread assigned by the DispatchQueue on an asynchronous way to make the process of deletion quicker.  

<img src="https://github.com/user-attachments/assets/6f2bd546-100b-4f94-87a8-fa085cc3e58a" height="800" />

```swift
private func deleteBusiness() {
        ...
        DispatchQueue.global(qos: .userInitiated).async {
            restaurantDAO.deleteRestaurantByName(restaurantName) { result in
                switch result {
                case .success:
                    userDAO.removeRestaurantFromUser(email: userEmail) { updateResult in
                        DispatchQueue.main.async {
                            switch updateResult {
                            case .success:
                                alertMessage = "Restaurant deleted successfully!"
                                viewModel.businessExists = false
                                restaurant = nil
                                userVM.userData?.restaurant = nil
                            case .failure(let error):
                                alertMessage = "Failed to update user: \(error.localizedDescription)"
                            }
                            showAlert = true
                        }
                    }
                case .failure(let error):
                    DispatchQueue.main.async {
                        alertMessage = "Failed to delete restaurant: \(error.localizedDescription)"
                        showAlert = true
                    }
                }
            }
        }
    }
```
In the provided code for the `DeleteBusinessView`, multi-threading is utilized to ensure that the deletion process is handled asynchronously, improving the performance and responsiveness of the app. The use of `DispatchQueue` allows the application to offload work to a background thread, while updating the UI on the main thread after the task is completed.

After the deletion process is completed, `DispatchQueue.main.async` is used to switch back to the main thread to update the UI. In this case, the alert message is shown to the user, and the business-related UI elements are updated (such as setting `viewModel.businessExists` to false and clearing the restaurant object).

The background thread performs the _heavy lifting_ (deleting data), while the main thread is used for updating the UI elements, such as showing an alert with success or failure messages.

- The app retrieves information of an Nutritional API using background threads for consulting food information using the DispatchQueue

<img width="682" alt="Screenshot 2024-12-02 at 11 09 00 PM" src="https://github.com/user-attachments/assets/d95e0784-3c2c-4b26-bbc5-258687cb4399">

<img width="327" alt="Screenshot 2024-12-02 at 10 52 00 PM" src="https://github.com/user-attachments/assets/7e14c7b8-31a4-4710-a48c-e3c4fff4183a">

- The app shows a pop up when the pickup time is about to come, this monitoring a timer instance through an asynchronous thread

 <img width="321" alt="Screenshot 2024-12-02 at 10 58 34 PM" src="https://github.com/user-attachments/assets/3fb74dd8-e79a-4ca1-813d-72a52d5ed4ac">

<img width="581" alt="Screenshot 2024-12-02 at 11 20 50 PM" src="https://github.com/user-attachments/assets/4f19f8b8-e727-47e8-8d94-63acd0454f57">

#### Edit restaurant multithreading
For this new feature which enables the user to edit their business. It was important to also focus on the performance and preventing the main thread block. For this we send the request that edits the business in the app's backend via an utility thread that allows the operation being performed without blocking the main thread.

``` swift
    private let distancesQueue = DispatchQueue(label: "5palas12.distancesQueue", qos: .utility)

    func editRestaurant(_ updatedRestaurant: RestaurantModel) {
        distancesQueue.async { [weak self] in
            guard let self = self else { return }

            if let index = self.restaurants.firstIndex(where: { $0.restaurantID == updatedRestaurant.restaurantID }) {
                DispatchQueue.main.async {
                    self.restaurants[index] = updatedRestaurant
                }
                self.calculateDistance(for: updatedRestaurant)
                self.loadRestaurantImage(for: updatedRestaurant) { [weak self] image in
                    DispatchQueue.main.async {
                        self?.restaurants[index].cachedImage = image
                    }
                }
            } else {
                print("No se encontró el restaurante con el ID: \(String(describing: updatedRestaurant.restaurantID))")
            }
        }
    }
```
![83E16358-41A2-4357-B055-1D43FAA70724_4_5005_c](https://github.com/user-attachments/assets/c5a922fe-f470-452b-bb4b-e3b0045e521a)

#### Loading Order list multi-threading

The app will now use a worker thread in the background to load the orders of the user as shown here:
```swift
    ...
        DispatchQueue.global(qos: .background).async { [weak self] in
            print("Fetching data on thread: \(Thread.current)") 
            
            self?.orderDAO.getAllOrders(byUserEmail: email) { result in
                
                DispatchQueue.main.async { [weak self] in
                    print("Updating UI on thread: \(Thread.current)") 
                    
                    switch result {
                    case .success(let orders):
                        self?.orders = orders
                        self?.errorMessage = nil
                    case .failure(let error):
                        self?.errorMessage = error.localizedDescription
                    }
                    
                    self?.isLoading = false 
                }
            }
```

Also, as this could be memory intensive, to avoid a hitch when loading the orders in the main thread and updating the UI, now the app starts to load the orders the moment of startup, so when the user looks at the orders, the loading time is significantly smaller since it had already started loading.

```swift
    func setupInitialDataFetch() {
        checkLoginStatus()
        
        if isLoggedIn, let email = UserDefaults.standard.string(forKey: "currentUserEmail") {
            DispatchQueue.global(qos: .background).async {
                ordersVM.fetchOrders(byUserEmail: email)
            }
        }
    }
```

#### Multi-threading when deleting an account
Now, it is possible to delete the user account. This is done using a background worker thread that manages the deletion process and then the UI is updated by the main thread. This was donde so the waiting times are reduced since this is a memory intensive operation.

If the user has an associated restaurant the deletion process is not possible.

<img src="https://github.com/user-attachments/assets/b91b35a4-ad29-4b88-970e-ec17a0437d8f" height="800">

We can see that the user needs to reauthenticate in order to delte the account successfully, this is due to security concerns.
<img src="https://github.com/user-attachments/assets/850e3d10-f4cf-4ae5-ba33-5a8b611d8961" height="800">

Everything starts by the assignment of a background thread being generated.

```swift
DispatchQueue.global(qos: .userInitiated).async {
user.reauthenticate(with: credential) { result, error in
	if let error = error {
		DispatchQueue.main.async {
			deletionError = "Authentication failed: \(error.localizedDescription)"
			isLoading = false
		}
		return
	}
	userDAO.deleteUserByEmail(email: email) { result in
		switch result {
		case .success:
			user.delete { error in
				DispatchQueue.main.async {
					if let error = error {
						deletionError = "Failed to delete account: \(error.localizedDescription)"
					} else {
						logout()
						isLoggedIn = false
					}
					isLoading = false
				}
			}
		case .failure(let error):
			DispatchQueue.main.async {
				deletionError = "Failed to delete Firestore record: \(error.localizedDescription)"
				isLoading = false
			}
		}
	}
}
```

### Local storage strategy
#### Cart Local Storage strategy
The cart product information is being stored on a JSON file stored on userDefaults each time a new product is added to the cart. This is important for the user to keep their cart on each session even if is offline or the application was closed. This also saves time by not sending to the app's remote storage or keeping it just in memory.
``` swift
    private func saveCart() {
        let encoder = JSONEncoder()
        if let encoded = try? encoder.encode(products) {
            UserDefaults.standard.set(encoded, forKey: cartKey)
        }
    }

    private func loadCart() {
        if let data = UserDefaults.standard.data(forKey: cartKey) {
            let decoder = JSONDecoder()
            if let decoded = try? decoder.decode([ProductModel].self, from: data) {
                self.products = decoded
            }
        }
    }
```

![6DA0E496-7D33-4E42-BA88-7EF0305D8F94_4_5005_c](https://github.com/user-attachments/assets/07b3efff-c5cb-4164-8f2a-0003483fa5ba)


### Caching strategy
#### Cart Caching strategy

The cart products images are being stored on an NSCache structure. This strategy is used for performance, so the app doesn't need to request the image to the web each time the cart is opened. Also when the app is closed the image is being persisted in the device. This allows to work in a better way improving the user's experience

``` swift
    private let imageCache = NSCache<NSString, UIImage>()
    func addProduct(_ product: ProductModel) {
        if let cachedImage = getCachedImage(for: product.photo) {
            products.append(product)
            return
        }
        
        downloadImage(from: product.photo) { [weak self] downloadedImage in
            guard let self = self else { return }
            if let image = downloadedImage {
                self.cacheImage(image, for: product.photo)
            }
            self.products.append(product)
        }
    }
    func cacheImage(_ image: UIImage, for url: String) {
        imageCache.setObject(image, forKey: url as NSString)
    }
    
    func getCachedImage(for url: String) -> UIImage? {
        return imageCache.object(forKey: url as NSString)
    }


```
![6DA0E496-7D33-4E42-BA88-7EF0305D8F94_4_5005_c](https://github.com/user-attachments/assets/225139f7-a07e-4771-b87f-d657ddce5ec9)

#### `UserStatsView` Caching implementation. 

Once the information stats are loaded for the first time, the data is saved in cache so it does not have to e calculated again and aggain

```swift
// ProfileStatsCache.swift
final class ProfileStatsCache {
    static let shared = ProfileStatsCache()
    private init() {}
    var stats: (moneySaved: Double, co2Saved: Double, weightSaved: Double)?
    var treesPlanted: String?
    func clearCache() {
        stats = nil
        treesPlanted = nil
        print("Cache cleared.")
    }
}
```

When the statistics ought to be fetched the system will check first if the stats have already been cached, if in cache, they will load instantly from cache reducing load times and resource consumption greatly.

```swift
// ProfileStatsViewModel.swift
    func fetchStats(for userEmail: String) {
        print("fetchStats called for userEmail: \(userEmail)")
        if let cachedStats = ProfileStatsCache.shared.stats {
            stats = cachedStats
            treesPlanted = ProfileStatsCache.shared.treesPlanted
            print("Using cached stats: \(cachedStats)")
            return
        }
        orderDAO.getAllOrders(byUserEmail: userEmail) { result in
            switch result {
            case .success(let orders):
                print("Orders fetched successfully.")
                self.calculateStats(from: orders)
            case .failure(let error):
                print("Failed to load orders: \(error.localizedDescription)")
            }
        }
    }
```

If new orders are created then the statistics need to be updated, this is managed using `CreateOrder` as a Publisher that sends a notification to `UserStatsView` making the current cached data invalid, which will make the Stats View understand that the statistics need to be calculated once again.

```swift
// CreateOrderView.swift
...
    print("Posting notification: .ordersDidChange")
        
    NotificationCenter.default.post(
        name: .ordersDidChange,
        object: nil,
        userInfo: ["userEmail": userEmail]
    )
...

// NotificationExtensions.swift
extension Notification.Name {
    static let ordersDidChange = Notification.Name("ordersDidChange")
}

// ProfileStatsViewModel.swift
...
init(userEmail: String) {
    self.userEmail = userEmail
    NotificationCenter.default.addObserver(self, selector: #selector(handleOrderChange), name: .ordersDidChange, object: nil)
}

...

@objc func handleOrderChange(_ notification: Notification) {
    print("Notification .ordersDidChange received")
        
    if let userEmail = notification.userInfo?["userEmail"] as? String {
        print("User email extracted from notification: \(userEmail)")
        ProfileStatsCache.shared.clearCache()
        fetchStats(for: userEmail)
    }
}
...
```

### EvC strategy in the new features

#### Payment Methods working both online and offline
Due to the nature of the management of the payment methods on our app, them being stored locally on a JSON file we can then, with no problem create or delete cards without a problem being online and offline.

- Displaying the cards online and offline:

<div style="display: flex; justify-content: center; align-items: center;">
    <img src="https://github.com/user-attachments/assets/62e6fc47-74c6-4519-8614-5b6a833f2d14" height="800" margin-right="10">
    <img src="https://github.com/user-attachments/assets/06a1b8b2-7ea0-4910-a70c-f2819f9a517d" height="800" margin-left="10">
</div>

- Adding cards offline and displaying online:

<div style="display: flex; justify-content: center; align-items: center;">
    <img src="https://github.com/user-attachments/assets/51c4ecb4-5eb1-468b-9227-8630efe3c2e9" height="800" margin-right="10">
    <img src="https://github.com/user-attachments/assets/9c799d9b-6017-4301-a741-95269b56c21e" height="800" margin-left="10">
</div>

## New views

- `DeleteBusinessView` is a newly created view that allows the user to delete the business he owns.

<img src="https://github.com/user-attachments/assets/6f2bd546-100b-4f94-87a8-fa085cc3e58a" height="800" />

- `BusinessEditView` allows the user tho change their business information

![83E16358-41A2-4357-B055-1D43FAA70724_4_5005_c](https://github.com/user-attachments/assets/03433279-b6ad-4fbb-b7a1-4d376062c28e)

- `CartView` creates a new feature that allows the user to make an order with several products

![6DA0E496-7D33-4E42-BA88-7EF0305D8F94_4_5005_c](https://github.com/user-attachments/assets/123e2a82-b064-4e3c-afc5-f16668d4ceb5)



## New BQ implementation

- **"How can the app make it easier for the user to understand the environmental significance of using the app?" (Type 2 BQ)**
    - In order to address the question, a `UserStatsView` was designed to present key metrics in an intuitive and user-friendly format. This view consolidates three critical pieces of information—CO2 emissions saved, money saved, and food waste prevented—into a clear and accessible display. By quantifying the user's impact in these areas, the app makes the abstract concept of environmental savings tangible and easy to understand.
    - The view uses concise, relatable metrics and, where appropriate, supplements them with comparisons (e.g., "about the same as planting X trees!") to provide additional context. This ensures users can quickly grasp the significance of their contributions without needing in-depth knowledge of environmental science or economics. The goal is to empower users to feel positive about their actions and to encourage continued engagement with the app.

<img src="https://github.com/user-attachments/assets/7d61f5fc-3db8-43b1-bdae-c0ed1944b400" height="800" />


- **" What are the peak times for order pickups, and how does demand vary during these periods?" (Type 4 BQ)**


- This question is valuable because understanding the peak times for order pickups allows businesses to better manage resources, optimize staffing, and improve customer satisfaction. By identifying when demand is highest, a business can anticipate customer flow, reduce wait times, and ensure adequate inventory and personnel availability during these busy periods.

- A bar diagram is an ideal way to visualize this data because it effectively displays the frequency of order pickups across different time periods, making it easy to spot trends and fluctuations. The x-axis can represent time intervals (e.g., hours of the day), and the y-axis can show the frequency of orders. This simple, visual approach allows quick identification of peak and low-demand times, helping businesses make informed decisions about how to allocate resources and improve service delivery during various periods of the day.


- **" What are the products that are being ordered the most by an user?" (Type 2 BQ)**
This feature assists users in making informed decisions by providing insights into their ordering patterns. By presenting a pie chart displaying the user’s most frequently ordered products, we enhance the overall user experience.

![CE93C55A-1872-4FC2-B319-B0776704262F_4_5005_c](https://github.com/user-attachments/assets/38323613-dc11-4b3b-817d-02e147aef626)



# Android

## Micro-optimization strategies

### Performance evaluation

4 scenarios were defined, one for each current feature: registering a new user, logging in, browsing through the home activity (where restaurants are displayed) and browsing through the map (where nearby restaurants to the user are displayed. The following are the performance results of the 4 scenarios:

**1. Logging in**
* CPU usage:

![image](https://github.com/user-attachments/assets/a253ba49-c7c5-49c7-ae82-f63374cf0117)

As it can be seen above, the apps thread "a5palas12" (the green one) was asleep for almost all the time during this scenario, this is because the scenario is a simple form that only has two fields and a button that sends the login request to firebase. The maximum CPU usage during this scenario was just as the app was opened, with a peak of 15% CPU usage.

* Memory usage:

<img src="https://github.com/user-attachments/assets/054cb2e3-b434-45b6-a038-6cc1d710ba9f" height="400">

As it can be seen above, the memory usage reaches a maximum of 89,8MB after 3 seconds of opening the app, but it stays relatively constant throughout the entire scenario. The memory category with most usage is "Native", which is from objects allocated from C or C++ code. Even though the project has no C++ code, the android framework uses native memory to handle various tasks like image assets. This "Native" and the "Graphics" categories take up approx. half of the memory usage, which means that in this scenario what takes up most of memory is pixel display, graphics handling, and so on.

**2. Registering**
* CPU usage:

![image](https://github.com/user-attachments/assets/fd942c61-f4f2-43da-8f8d-268532edcab2)

Similarly to the previous scenario, the apps thread "a5palas12" (the green one) was asleep for almost all the time during this scenario, this is because the scenario is a simple form that only has five fields and a button that sends the register request to firebase. The maximum CPU usage during this scenario was somewhere between the middle, with a peak of 8% CPU usage. Which is less than the CPU usage of the login scenario.

* Memory usage:

<img src="https://github.com/user-attachments/assets/45a55e06-d541-4e86-85eb-cb62f908881f" height=400>

As it can be seen above, the memory usage starts at ~57MB and increases steadily yet with a very mild gradient and barely reaches the 64MB mark by the end of the scenario. The category that takes up most of the memory in this scenario is "Code", which is memory that the app uses for code and resources, occupying almost a third of the memory usage. For some reason, this scenario takes less memory space than the login scenario. One would think that if there are more fields to fill, memory objects would take more space.

**3. Browsing through home**
* CPU usage:

![image](https://github.com/user-attachments/assets/608b416e-a11b-4e1f-a1dc-b02202f3a290)

As it can be seen above, the apps thread "a5palas12" (the green one) was way more active than during the logging in scenario. It even had a "Waiting" state for almost 0.2s just at the beggining of the scenario because the app had to wait for the login request and its result. It is not considered negatively because there is nothing else the app could do at that time (if login was not successful, no point in showing the Home). The maximum CPU usage during this scenario was also at the beggining, with a peak of 27% CPU usage, just before starting to retrieve data from Firestore. 

* Memory usage:
<img src="https://github.com/user-attachments/assets/d34eb45c-5a2c-43f3-9e9b-baf911091d51" height=400>

As it can be seen above, the memory usage reaches a maximum of 520,8MB just as the scenario begins. This huge increase is due to the fact that when the restaurant's information from firebase is retrieved, the URLs of the photos are loaded into ImageViews using Glide. And every single restaurant fetched has its associated image. This is why 71% of memory usage of this scenario belongs to the "Graphics" category alone during peak usage.


**4. Browsing through map**
* CPU usage:

![image](https://github.com/user-attachments/assets/d56bdce2-6c09-4a9d-9ecc-c082e5e8c592)

As it can be seen above, the apps' threads were way more active than in any other scenario. There are two peaks identified: the first one is just after the map button is tapped from the Home, you can see there is a gap between both activities because the map activity needs to render the map, obtain the user's location and fetch the nearest restaurants to the user. The second peak occurs when the map is zoomed out (new map tiles are needed) and moved (since 15th second), the scenario moved into a cluster of pins that could explain that second peak. The maximum value during the first peak is 50%, and the maximum value during the second peak is 52%. Another detail to note is that this scenario has much more threads working, there are a lot (more than 40 out of 131) of "androidmapsapi" threads related to the rendering of the map. 

![image](https://github.com/user-attachments/assets/ea0ee3b8-6f9b-4986-b1d5-5431c7883bb5)


* Memory usage:

<img src="https://github.com/user-attachments/assets/6679a625-ff9a-4d67-af51-6b2dfa241af7" height=400>

As it can be seen above, the memory usage reaches a maximum of 656,9MB just as the scenario begins (the map activity is called). The two biggest memory categories during this peak are "Graphics" and "Native", occupying ~86% of the memory usage. This is reasonable, as the map feature needs graphic resources as pins, latitudes and longitudes, streets, etc. Once the pins are in the map, as well as the user location, the memory decreases significantly to approx. 250MB (less than half the peak memory usage), maintains constant through the rest of the scenario with a little increase when a cluster of pins is discovered while browsing through the map (around 15s into the scenario). 

### Micro-optimization implementation

First, we replaced all the findViewById() functions with binding, as shown below. As seen during class, findViewById() is an expensive call, especially if it is done frequently and in nested layouts. Replacing with binding is considered a micro-optimization.

![image](https://github.com/user-attachments/assets/520ec083-0f20-49ce-a105-c36538583e3a)

Second, we removed some resources (like images) that were used but just as guides but never in real usage (for example, as xml tools). This helped reduce APK size. The image below was used to have an idea of what an actual profile would look like, note that inside the ImageView in the xml, the src image is shown as a "tool". It was deleted from the project.

![image](https://github.com/user-attachments/assets/d6b04f36-c8e5-4b79-aea9-8e93a41be665)

## New features

Users can now create a business that would immediately be included in our DB. We considered to only allow a maximum of one business per user, this seemed most logical. 


<img src="https://github.com/user-attachments/assets/1e1ac734-2341-439b-9863-96046d42fd6e" height=500>


### Multi-threading strategy

There is a coroutine running that checks if there are any changes done in the DB after the restaurants were already fetched into the local device. If there is any change (like a restaurant changing its name, or a new one being created), the coroutine updates the respective info.

<img src="https://github.com/user-attachments/assets/b20b4e81-dc61-4cff-91b6-e3e2e9b423aa" height=500>

<img src="https://github.com/user-attachments/assets/0c1b259f-ec65-4712-963b-1e521355c28d" height=500>

La fondita de Don Armando got its name and photo changed

### Local storage strategy

There is now a strategy that saves the user's last location when they last used the app. So instead of only obtaining the precise location of the user, the strategy checks first their previous location.

### Caching strategy

There is now a caching strategy that caches the nearest restaurants to the user. This makes sense because in most cases users won't be moving from city to city, caching the nearest restaurants is reasonable because they are going to be the most common restaurants fetched each time.

### EvC strategy in the new features

If the request to create a restaurant by the user fails (connection lost), the message given to them is clear and submitted data isn't lost after pressing the "Save Business" button.

## New views

There is now a search view that allows the user to search their favourite restaurants.

## New BQ implementation

Type 4: What type of restaurants/markets are joining our app?

This would be helpful to identify market trends in the food industry. Are some cuisines becoming more popular and joining us more frequently? This would be a discovery helpful to investors or entrepreneurs who want to begin their businesses.

<img src="https://github.com/user-attachments/assets/a2070cf5-2172-465b-94f3-596afe2e62cb" height=300>

## Video link
https://www.youtube.com/watch?v=ljqbNx5Nmoo&ab_channel=WolfF
