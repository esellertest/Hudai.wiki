# Software Requirements Specification for ESeller Online Shop
# Prepared by
1.	Dip Roy - 1912355042
2.	Sunjare Zulfiker - 1912050042
3.	Ankur Chowdhury - 1911844042
4.	S.M Ashraful Hasan - 1911570042
5.	Fahid Shadman Karim - 1911110642


# 1. Introduction
## 1.1 Purpose
ESeller is intended to provide complete solutions for vendors as well as customers through a single get way using the internet. Where customers can easily order necessary products through the internet and receive products through cash on delivery. It is the online bridge between vendors and customers. It will enable the customer to browse through the shop and add the product of his choice to the cart or delete it from the cart and order them online without having to visit the shop physically by creating an ESeller account. The administration module will enable a system administrator to maintain various lists of product categories and add new products or delete stock-out products.
1.2 Intended Audience and Reading Suggestions
1.    Make daily necessary shopping easier.
2.    Ensure customers a safer payment option.
3.    Also provide cash on delivery besides the online payment option. 
4.    Centralize Information for further reviews of customers and sellers.
5.    Ensure the products have good qualities and validities.
6.    ESeller ensures the customer gets their product within a specific time.
## 1.3 Product Scope
ESeller is an online platform that helps people to purses all kinds of daily needs easily from anywhere including ESeller map. Also, a vendor can sell their products easily online besides offline.  So, both customers and sellers can save their time. Customers can also get rare products easily. This system also allows the customers to maintain their cart to add or remove the product over the internet.


## 2. Overall Description
### 2.1 User Classes and Characteristics
This e-commerce portal will assist approved electronic retailers in selling their products online as well. It will also assist ordinary people in purchasing electronic goods based on their needs through this platform. To easily purchase their desired product, users must be knowledgeable with the internet and have access to it from anywhere in the world. Users are also familiar with terms connected to online shopping, such as Shopping Cart and Transactions. Anyone can use User Login to access the website and receive any type of product delivery service. The product list, product details, pricing, and comparisons with related products are all available to users. Because the purpose of the client display is to sell things, it will be developed in accordance with the procedures that a customer must take to purchase a product. The user can also cancel the order and change the products they want to buy. The user has the option to cancel the order. However, the cancellation must be made within a certain amount of time, such as 24 hours.

### 2.2 Operating Environment
This program will run on Windows. It is expected to work in all major web browsers (Chrome, Mozilla Firefox, Microsoft Edge, Opera).
Keyboards and mouse are essential inputs, and monitors are required output devices. Users can use their own unique id to access the internet and obtain our services.

###  2.3 Design and Implementation Constraints




### 2.4 Assumptions
1. Customers must sign up and login their account to buy anything
2. Customers must have to choose a unique username while creating an account.
3. After sign up, customers must input the correct username and password to login to their account.
4. Customers may not update or change their account username
5. The UI should be user friendly so that everyone can order products from the shop.
6. Admin may not view customers' information and previous orders on the system.
7. Admin is not permitted to purchase items from the shop.
8. Customers may update or remove the product from the cart

## 3. Requirements
### 3.1 Functional Requirements
1. As a user, I would like to create a profile and log in to the platform so that I can use it.
     Acknowledgement:
	* Users can build a profile by providing information such as their name, email address, and phone number.
A user with a registered account can access the system by entering their email address and password.
	A user can only have one account if they utilize the same email address.
	Users must pass through a captcha verification mechanism to determine whether they are human or not.
	Users can create a user name for their profile, making it easier for them to log in.
2. As a user, I would want to place an online order for a product.
     Acknowledgement:
	The user must look for a variety of products in an online store.
	The pricing of the goods and other information can be viewed by the user.
	If the products are available, they can select and add them to the cart (a maximum of 5 per product).
	To confirm their order after adding things to the cart, users must provide an email address, phone number, and shipping address.
	The user can read product reviews and compare the product to others in its category.

3. As a user, I would like to make contact with the admin.
     Acknowledgement:
	In the event of a delivery failure, the user can contact the admin.
	If the delivered product is not satisfactory, the user can contact the admin.
	Users can share their product experience as well as suggestions for future shop improvement.
	Before the shipping day, the user will be alerted via phone.

4. As a user, I'd like to see my previous product orders.
      Acknowledgement:
	The user can look up their previous orders.
	The same products can be reordered from the user's order history.

5. As a user, I would want to see a wish list as a user.
      Acknowledgement:
	Products can be saved to a user's profile as a wish list.
	If any enticing offers are available for the saved products, the user will be notified.





















3.2 Other Nonfunctional Requirements
3.2.1 Performance Requirements
•	A large number of people should be able to access the website at the same time.
•	After providing the user’s name and password, the response time for login should be no more than 3 seconds, with a maximum response time of 10 seconds.
•	The system must show the appropriate error reports.

3.2.2 Security Requirements
•	The database will be secured.
•	No one but admin can access database and see, edit or delete records and important information.
•	Getting the right information in front of the right people.

3.2.3 Safety Requirements
•	Due to a virus or any system failure, the database might be destroyed at any time. As a result, a database backup is essential to ensure that the information in the database is not erased.

3.2.4 Software Quality Attributes
•	Availability: The system must always be up and running.
•	Usability: Software may be reused without loss of quality.
•	Testability: The system must be divided into parts for testing purposes.
•	Efficiency: The system should make efficient use of processor and storage capacity.
•	Maintainability: Maintainability for the system must be simple.
