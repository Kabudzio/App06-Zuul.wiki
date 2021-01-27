# App05: Product Stock Application (with console based UI)
*Students need to take a copy of this wiki page for their documentation, See [Wiki Documentation](https://github.com/BNU-CO452/BlueJ-Apps/wiki/CO452-Wiki-Documentation) which has a link to a video demonstration*
## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench.  It is based on the Stock Manager which contained a list of products that were being stocked and sold.

This application uses the **StockManager** and **Product** classes from App04 and adds a user interface class **StockApp** and a **Program** class which can be used to run the application without having to create any objects first.

The **InputReader** class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.

![Class Diagram](file:///C:/Repository/BlueJ-PartA/app05-stock/App005%20.jpg)

## Requirements
### Feature Stage 1 - User Output   
The application should be a standard Java Application with a **Program** class and a main() method which can be used without creating a Program object.
The main() method in the Program class should create a **StockApp** which can print out a simple heading with the name of the application and the author name (you).  It should look something like what is shown below   

![Program Heading](file:///C:/Repository/BlueJ-PartA/app05-stock/App005%20.jpg)   
Most methods accesses by the user should include good, clear messages to the user (System.out.println), and any method should print out messages to the user that cover most of the simple mistakes a user could make.  Marks will be deducted for unclear or incomplete messages to the user.
### Features Stage 2 - User Menu
The first feature that is required by the user is to be offered a menu of choices.  The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-
1. **Add** a new Product to stock list
2. **Print** all the products in stock
3. **Quit** the application
### Features Stage 3 - Additional Features
Once the basic menu is working then extend the menu to offer the following additional features.  You may want to use the **StockDemo** class to add more products to the stock to make testing easier.
1. **Remove** a product from stock list
2. **Deliver** a quantity of product (between 1 and 100)
3. **Sell** a quantity of product (between 1 and 100)
4. **Print** all the products in stock
5. **Search** and print a list of products based on part of the product name
6. **Low Stock** print a list of products whose stock levels are low (between 1 and 5)
7. **Re-Stock** Re-stock all the low stock items up to a set minimum level (between 1 and 10)
8. **Quit** the application     

## Program Design
### UML: Use Case Diagram
![UML: Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/UCD-App05.jpg)

### UML: Class Diagram (10 marks)
#### Visual Paradigm
Visual Paradigm is a full CASE (Computer Aided Software Engineering) tool that can generate code from diagrams and diagrams from code.  Only the Standard Edition and above can create a class diagram from java code.  So you can use that by downloading and installing the 1 month free trial edition or use the Enterprise Edition from BucksAnywhere.   

Please watch this video [How to Create Class and Use Case Diagrams using Visual Paradigm](https://www.youtube.com/watch?v=_eiKjYQ99ZM&feature=youtu.be&ab_channel=DerekPeacock)

*The student must replace this UML diagram with their own class diagram!*

![UML: Class Diagram](https://github.com/BNU-Comp-Jakub/BlueJ-PartA/blob/master/app05-stock/App005%20.jpg?raw=true)   
## Testing

### Black Box Testing (10 marks)
*The student must complete the following black box tests.  The actual product name and id can be changed*
* Test Number	Test Purpose	Input	Expected Result	Actual Result	Comment
* 01	Add Product	Id = 1
* Name = Apple	Product Added	Product Added	
* 02	Add Product	Name = pineapple
* Id = 2	Product added	Product added	
* 03	Add Product
* 	Name = pen
* Id = 3	Product added
* 	Product added
* 	
* 04	Add Product
* 	Name = Pineapple pen
* Id = 4	Product added
* 	Product added
* 	
* 05	Add Product
* 	Name = Apple Pen
* Id= 5	Product added
* 	Product added
* 	
* 06	Add Product	Name = New Product
* Id = 103	Error	Product Added	The program creates the space for the product to be delivered
* 07	Add Product	Name = “  ”
* Id = 116	error	Product added	The program creates the space for the product to be delivered

* 08	Remove Product	Id = 116	Removed Product	Removed Product	
* 09	Remove Product with wrong ID	Id = 66	Error no product removed	Error no product removed	
* 10	Print All Products	PrintAll	6 Products Listed	6 Products Listed	
* 11	Deliver Product	Id = 4
* Number = 5	Delivered	Delivered	
* 12	Deliver Product
*  -value	Id = 4
* Number = -2	Not added	Not added	
* 13	Sell Product	 Id = 4
* Number = 3	Number decreased to 2	Number decreased to 2
* 	
* 14	Sell Product -value
* 	Id = 4
* Number = -2	Error	Product added itself	Program added the number as it was a - number

* 15	Sell Product by a higher value than available	Id = 4
* Number = 6	Error	Error no reaction	
* 16	Search Product	Name = Apple	Found Products containing Apple	Found Products containing Apple
* 	
* 17	Low Stock	LowStock	Found all Items below quantity of 5	Found all Items below quantity of 5
* 	
* 18	Re Stock	ReStock	Adds 5 to all products below quantity of 5	Adds 5 to all products below quantity of 5  

https://github.com/BNU-Comp-Jakub/BlueJ-PartA/blob/master/app05-stock/Terminal%20Testing%20Proof

## Evaluation (10  Marks)
*Imagine that Amazon were considering switching to use your java application, name the 5 most important features that you would need to add in order for it to be useable to Amazon*
* 1 Track sold Items would be important to determine popular items
* 2 Print most popular to find which items sell the most
* 3 Print Least popular to find the items that may need improvment
* 4 Item categories should be made to search in categories 
* 5 Report Item would track Items that arrived broken without counting them as sold. 