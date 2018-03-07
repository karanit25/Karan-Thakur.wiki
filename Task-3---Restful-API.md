Restful webservices are mostly used for CRUD operations and having direct mapping to GET,POST,PUT and DELETE methods so I have categorized the test cases based upon methods.   
Best Buy API playground is having below listed endpoints. I have covered "/products" & "/categories" in the test plan and same way "/stores" & "/services" also can be covered so to avoid redundancy these are left. However "/version" & "/healthcheck" both are covered under GET method scenarios. 

**Endpoints**   
/products - a subset of ~50,000 products available at Best Buy.   
/categories - All product categories and their subcategories/path.   
/stores - A list of all Best Buy store locations.   
/services - A list of all services available at Best Buy stores.   
/version - Displays the current version of the application.   
/healthcheck - Displays the information about the application's health.      

**Below are the scenarios** -   

**GET Method**   
1.GET request for product query By Id and verify response payload with expected v/s actual attributes.   
Expected Result - Product with request Id shall be retrieved with correct attributes.   

2.Get request for all products and verify response.   
Expected Result - It shall retrieve all available products.   

3.Get request for all products With Limit=1.   
Expected Result -It shall retrieve single product as per specified limit.   

4.Get request for all products Skip by 51959.   
Expected Result -If Total number of products=51960 then it shall retrieve single product by skipping rest 51959.   

5.Get request for all product sorted by highest price (descending).   
Expected Result -It shall retrieve all products and sorted in descending order by price.   

6.Get request for all product sorted by lowest price (ascending).   
Expected Result -It shall retrieve all products and sorted in ascending order by price.   

7.Get request for all product but only show the name and price in the response body   
Expected Result -It shall retrieve all products but shall display only name & price.   

8.Get request for product with requested type as "HardGood" in the result   
Expected Result -It shall retrieve only products of requested type "HardGood".   

9.Get request for all product of price less than or equal to $1.00   
Expected Result -This is to verify less than or equal to condition (<=1) so products having price less than or equal to $1.00 shall be displayed.   

10.Get request for all product of price less than 30 and 'star wars' in the name   
Expected Result -This is to verify less than condition on price as (<30) along with filter on name.   

11.Get request for all product of price either $0.99 or $1.99    
Expected Result -This is to verify Either-OR condition on price so product having price either $0.99 or $1.99 shall be retrieved.   

12.Get request for all product of price of more than $10   
Expected Result -This is to verify Greater than condition (>10) so products having price greater than 10 shall be retrieved.   

13.Get request for all product of type are not HardGood or Software   
Expected Result -This is to verify Neither-Nor condition on product type so products which are having type as hardGood or Software shall not be retrieved.   

14.Get request for all product that are in category name Coffee Pods.   
Expected Result -This request applies query on category name and shall retrieve products which are having category name as Coffee Pods.   

15.Get request for product with limit=1 and skip=1   
Expected Result -This request applies limit=1 so single product shall be retrieved by skipping first product.   

16.Get request for product by specific category ID   
Expected Result -This request applies filter by category Id so products having requested category Id shall be displayed.   

17.Get request to check Server Health   
Expected Result -Shall retrieve uptime and total number of available documents(products,stores,categories).   

18.Get request to check Server Version Info   
Expected Result -it shall retrieve current running version.   

**POST Method**   
19.POST request to create new product.   
Expected Result -It shall create new entry with requested payload attributes. 

**PUT Method**   
20.PUT request with specified product Id to update the existing record   
Expected Result -This request shall update request product Id with given parameters and if resource is not availble for updation then create a new one.      

**DELETE Method**   
21.DELETE request with specified product Id to delete the existing record   
Expected Result -This request shall delete the request product by Id.   

**Rest API Automation Suite Information -**   

I have used below listed libraries to automate the Rest webservices.   
   
**RestAssured** -Its a Java library for testing REST services. It supports XML and JSON formats. Its having Gherkin structured syntax which is a kind of BDD implementation to increase readability of test scenario.   
**TestNG** - Its a TDD implementation and provides very useful annotations to make test execution smooth also it generates report for execution of test suite in html and xml format.   
**Maven** - Its well known build tool for Java to take care of dependencies to build the project.   

**Project Architecture -**    

**Test Classes**-   

https://github.com/karanit25/Karan-Thakur/tree/master/src/test/java/com/qa/test   
   
**DeleteCallProduct.java** --> having 1 method to run DELETE request. it refers product id from config.properties file.       
**GetCallProductTest.java** --> having 16 methods for GET request.   
**PostCallProductTest.java** --> having 1 method for POST request.      
**PutCallProductTest.java** --> having 1 method for PUT request. it refers product id from config.properties file.     
**ServerHealthCheckTest.java** --> having 1 method for GET request to check Server Health.  
**ServerVersionInfoTest.java** --> having 1 method for GET request to check Server Version.  

**Base classes** -   

https://github.com/karanit25/Karan-Thakur/tree/master/src/test/java/com/qa/base   
   
**FunctionalTest.java** --> Having setup steps for GetCallProductTest.java  and ResponseSpecBuilder, ResponseSpecification amd ResponseBody initialization.    
**PropHandler.java** --> PutCallProductTest.java & DeleteCallProduct.java are making use of this class to read config.Properties   

**Configuration File**   
https://github.com/karanit25/Karan-Thakur/blob/master/src/test/java/com/qa/config/config.properties   

We need to **update product id** to be used by PUT & DELETE call. If this is not updated then DELETE call will fail in case product id is not available for deletion.   

**POM.XML -**   
Its available at root directory and having all needed dependencies and plugins to be used by suite.   
https://github.com/karanit25/Karan-Thakur/blob/master/pom.xml   

**TestNG.XML -**   
Its Automation Suite File which is having configuration for all test classes to be executed.   
https://github.com/karanit25/Karan-Thakur/blob/master/testng.xml   
 
**Execution Steps -**    
1.Import maven project into an IDE (IDE shall have maven and TestNG plugins installed - Eclipse IDE used).      
2.Make sure maven download all the needed dependencies specified in POM.XML.    
3.**Update config.properties file with available product id for DELETE request**.    
4.Individual Test class can be executed by **Run As--> TestNG Test**   
5.Complete Test Suite can be executed by **testng.xml-->Run As-->TestNG Suite**    
6.Complete Test Suite can be executed from **pom.xml-->Run As--->Maven test**     
7.It can be simply triggered from command line as well. From root directory just fire     
 **mvn clean test -DsuiteXmlFile=testng.xml** 

**Execution Report -** 
Test Suite is having 21 testcase and after execution report will be generated under "/target/surefire-reports/index.html"   










