# **User Story 1 (Developer)**
As a _programmer_, I need to be able to access data from the database so that user information, access level, and cart information can be accessed. 
### **Acceptance Criteria**
_Scenario 1:_
Given that the database and backend calls to the database are set up correctly, in front/back end development, I should be able to access these calls and then manipulate the data for the user.

### **Task Breakdown**
1. Create MySQL Admin Account
2. Give credentials to programmer

_Acceptance testing finds that the programmers can access the database including the information of users and their carts._

# **User Story 2 (Admin)**
As an _admin_, I would like to be able to login, see the purchase history of users and the seller history of vendors, and then log out.
### **Acceptance Criteria**
_Scenario 1:_
Given the website recognizes user login information and an admin status upon login, a hub that displays user/seller history will become visible to the client. This will only be visible to the admin and allow them to access the desired information. Admins can log out using the log out button available to all users.
### **Task Breakdown**
1. Create UI
2. Create Database
3. Create Authentication Middle-ware
4. Connect Middle-ware with UI and Database
5. Request and Display User/Seller history

_Acceptance testing finds that the admin can successfully login and log out, but the ability to see history of sellers and any new accounts will be added at a later date._

# **User Story 3 (Buyer)**
As a _buyer_, I would like to login, find products I would like, and logout. 
### **Acceptance Criteria**
_Scenario 1:_
Given the website recognizes user login information and allows access to searching products to users of all login statuses, the site will have a search bar available to the user. The user should then be able to intuitively find their desired products using keywords. Buyers can log out using the log out button available to all users. 
### **Task Breakdown**
1. Create Login / Browse / Search UI
2. Create Middle-ware function to search for items
3. Request and Display product information
4. Logout UI Button (in Profile page)

_Acceptance testing finds that the buyer can successfully login, search the store, add products to their cart, checkout, and log out._

# **User Story 4 (Seller)**
As a _seller_, I would like to be able to view my products and any relevant sales data. In addition, I would like to be able to add/remove products and receive payments.
### **Acceptance Criteria**
_Scenario 1:_
Given the website recognizes seller status upon login, a hub specifically for sellers will become available to navigate to. It will display sales data for their products, allow them to add and remove products, and allow them to transfer sales from their LegalPaperWeights account to their bank account. This will require communication between the front end and the database storing this information. Sellers can log out using the log out button available to all users.
### **Task Breakdown**
1. Create UI
2. Create Database
3. Create Authentication Middle-ware
4. Connect Middle-ware with UI and Database
5. Request and Display Seller history
6. Add and Remove items to marketplace
7. Logout UI Button (in Profile page)

_Acceptance testing finds that the seller can successfully login, upload items to sell, receive their funds, and log out._

