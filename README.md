# Microsoft_Access
Database based on relationship, queries and forms.

###AC 5.1 & AC 5.2 

Table Creation, Data Types, and Field Sizes:
Using a design process, I created six separate tables in Microsoft Access: Customer, Order, Sandwich, Order-Item, Delivery, and Payment.
I have changed the default MS Access text size of 255 characters and set smaller field sizes where needed. This help me to keep data within the limits I have chosen. For example, the Post Code field in the Customer and Delivery tables is limited to 8 characters. First Name field is limited to 30 characters, while order and payment status is limited to only 15 characters.
I used AutoNumber for Primary Keys (PK) so that MS Access gives every new record its own unique number automatically. This mean staff doesn’t have to enter these numbers themselves. For Foreign Keys (FK) I used number (Long Integer) parameter so they can match the Primary Keys in the tables they are connected to. While still preventing you from entering values in FK, because it is generated as a PK with AutoNumber in the other table.
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/495f394f-17a8-4a5a-99e9-40214103a480" />

###AC 5.3 

Relationships and Referential Integrity:
I opened the Relationships window in MS Access to connect all six tables using One-to-Many relationships. I did this by linking Primary and Foreign Keys from different tables.
The connections are:
•	Customer.Customer ID connects to Order.Customer ID
•	Order.Order ID connects to OrderItem.Order ID
•	Sandwich.Sandwich ID connects to OrderItem.Sandwich ID
•	Order.Order ID connects to Delivery.Order ID
•	Order.Order ID connects to Payment.Order ID

When setting up these relationships, I also ticked the "Enforce Referential Integrity" box. It helps to keep the data correct and prevents mistakes when adding or deleting records. For example, staff cannot create an order using a Customer ID that is not already in the Customer table. It also prevent a customer record from being deleted if there is an order linked to it:
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/c8247f71-c7c2-456e-a307-308076fda6e7" />

###AC 5.4 

Data Entry Validation:
To avoid mistakes when staff is entering data, I have added validation rules directly into the table properties. These rules check the information and stop certain incorrect values from being entered.
1.	Presence Check (Required Fields): I set the required property to Yes for important fields like (First Name, Last Name, Sandwich Name, and Quantity). It means a record cannot be saved if any of these fields is left empty.
2.	Range Validation: In the OrderItem table, I set the Quantity validation rule to ‘>=1’ and added the message "You must order at least 1 sandwich." This stops staff from entering a quantity below 1. I also set the Sandwich price validation rule to ‘>0’ so that the price can’t be zero or less.
3.	Restricted Text Lists: For Payment Method and Order Status, I used validation rules such as ("Cash", "Card", "Online") and ("Pending", "Preparing", "Completed", "Cancelled"). Which means only these options can be entered, it helps to avoid spelling mistakes and other incorrect entries.
4.	Input Masks: I applied an input mask >LL00 0LL;;_ to the postcode field. It changes lowercase letters into uppercase letters and makes sure the postcode is entered in the correct format.

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/498a7d96-1580-4f48-9116-20619a7d9802" />
<img width="975" height="522" alt="image" src="https://github.com/user-attachments/assets/b78f03c7-57e0-47d8-a81e-00e75cb44df2" />
 

###3.2 

Spreadsheet Data Import Evidence:
I used External Data tool in MS Access to bring the customer and sandwich data from Excel into the database.

Visual proof:
 <img width="975" height="531" alt="image" src="https://github.com/user-attachments/assets/430d6772-78f1-4e21-8fec-8fb8a1b56161" />


###Applying queries (1 - 6)

###Query 1 & 6: 
Search Customer By First Name and Sandwich By First Name. 
The purpose is to find customer information by entering their name instead of manually searching through the Customer table and the same way logic is applied for Sandwich By Name query.
Steps in Microsoft Access (I chose Customer table as an example):
1.	Selected the fields I want to display:
•	Customer ID
•	First Name
•	Last Name
•	Post Code
2.	Under the First Name field in query properties (in criteria field) I have entered:
[Enter customer name]
So that every time I want to research for a customer, I simply need to enter his name in parameter prompt and his chosen personal details will pop-up without need of manual searching through the dataset.
Here it is:

###Query no. 1
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/cf57053b-a6ac-4800-81fd-90dc761b0cf9" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/5fea0a54-2547-442e-8288-68ea39ae5a64" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/eaecb9ef-03bd-439a-82e0-945646ce5df6" />
From all of the list only a record with my chosen name gets displayed. It is single table query.

###Query no. 6 (Sandwich By Name):
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/3105eecc-66bd-415c-9a74-c1480f95b29c" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/02dd70ec-75cf-4371-88f0-3cac93b9af37" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/78b44950-8388-4157-b956-1f3b18315e35" />
A single table query displayed by a sandwich name.

###Query no. 2, 4 & 5:

Combining 2 separate tables:
For my third query method I have connected two tables: 
I have selected specific fields from each table so that the results would display all of the chosen information from these tables connected together in single query.
I also added criteria so that the validation rule could be applied.
When I run the query, MS Access ask me to enter a ‘start date’ and an ‘end date’. After entering both dates, it display all matching records within that period, displaying details from (Delivery/Payment and OrderItem) queries.
This makes it easier to find and check specific details about an order from a specific period without having to search through each table separately, which is enormous amount of work and requires a lot of time.
Step-by-step evidence below:

###Query no. 2
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/90131e2f-3674-43cc-a783-008c972b015c" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/f34c6c44-0388-4fe5-a984-85a3a0aad0b9" />
Results were found by adding a date frame.

###Query no. 4:
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/f2a1732e-786c-4d33-b93c-2457d10a71af" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/24f8d02b-0e22-4e19-a6bd-54261f1b0118" />
These results were found by adding a sandwich name.

###Query no. 5:
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/f24d8647-a246-41a6-bf7b-632b05f6ca59" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/46bcec60-a716-43a2-ba7b-7851f766d836" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/38de26bf-3d41-4517-99d3-7e8c2c59283d" />
As you can see their both linked through Order ID.

###Query no. 3:

For my third query type I connected three tables: 
Customer, Order and OrderItem. I have selected specific fields from each table so that the results would display all of the chosen information from these tables connected together in a single query.
I had to add a criteria, so I chose to display results by Date/Time field as in Order table. I used the following command:
Between [Enter start date] and [Enter end date]
When I run the query, MS Access asked me to enter a ‘start date’ and an ‘end date’. After entering both dates, it displayed all matching records within that period, showing details from (Customer, Order and OrderItem) tables combined in a single query.
This makes it easier to find and check specific details about an order from a specific period without having to search through each table separately, which is enormous amount of work and requires a lot of time.
Step-by-step evidence below:
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/b45e345d-8ea7-4c9e-b6d0-382aa7704ed8" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/26dd4dd1-e882-48d3-9a8c-214fd34399f0" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/7b2ec6ed-1b7b-4902-ae17-f87ff7a690fb" />
I also chose a Short Date format while applying Date/Time parameters, so I could simply enter just date at parameter prompt and get the results.


###Forms:

For my forms, I chose six tables: 
(Customer, Delivery, Order, Order Item, Payment and Sandwich)
I selected the fields I needed for my Form from all available tables. I created a form based on a query table.
It gave me the option to design it and name it in the Design View format.
I chose the optional fields and got back to Form View.
To do that I had to Enter a Criteria that I have applied earlier.
Here is a display of evidence:

###Form no. 1 (Customer):
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/add6e92e-295c-4267-a473-42210b5c62f7" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/b5e3024c-2852-41b0-b4cb-4b07fee596b8" />
Displays a table created as a form with fields that have been chosen by me as an example of what it could look like for a crew member.
*This particular form displays a customer details.

###Form no. 2 (Delivery):
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/334ffda9-1ec1-4547-9305-53720811671a" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/bd2241c3-d124-4373-b8fe-57035a2e0e90" />
Displays a table created as a Form with Fields that have been chosen. 
*This particular form displays a delivery details.

###Form no. 3 (Order): 
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/37c4b712-066f-41e1-95cb-1def085e24f0" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/b04d9b76-1f34-4706-af6b-616fd288564b" />
Displays a table created as a form with fields that have been chosen by an ‘admin’ for a ‘crew member’. 
*This particular form displays order details.

###Form no. 4 (Order Item): 
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/10932d0a-54af-4b7a-bf31-8fd8729806b3" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/c7e18f7f-aad3-41ce-a471-38bfd695c485" />
Displays a table created as a form with fields that have been chosen. 
*This particular form displays order by item details.

###Form no. 5 (Payment): 
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/087dea43-328c-470e-8154-c39955347b57" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/0cda4b6f-5787-48db-9f1c-0a9325b1738a" />
Displays a table created as a form with fields that have been chosen. 
*This particular form displays payment details.

###Form no. 6 (Sandwich): 
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/aefea94f-cbea-4fcf-96fb-36ff244865f0" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/f152ee0e-9468-4bd0-b83a-4e4ca0a85196" />
Displays a table created as a form with fields that have been chosen. 
*This particular form displays sandwich details.

The main purpose of a form is to make it easier for employees to use and apply it. 
It allows employees to view the required information without having to open and search through tables or queries themselves, which should be allowed only for an ‘admin’.


