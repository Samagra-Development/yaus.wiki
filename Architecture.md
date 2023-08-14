### High level overview of Yaus Architecture
![Yaus HLD](https://github.com/Samagra-Development/yaus/blob/master/docs/images/hld.png)

This diagram depicts a high level overview of yaus architecture. Don't worry if everything seems unfamiliar to you we will be diving into all of these things one by one in this guide.

Before diving into the details of each technology used lets break the whole architecture into small parts. Yaus is comprised of mainly these parts
* Database       : To persistenlt store the links
* Cache          : To cache the links for faster response time
* Server         : To handle all the business logic
* Messaging Queue: To perform side affects asynchronously
* Web client      : To interact with the yaus backend
 #### About Database
Yaus uses a SQL database to store link data persistently. We use PostgreSql for this purpose since it is already battle tested and known for its extensibility, reliability, and adherence to SQL standards.

##### Database Schema
Here is a simplified representation of the Yaus database schema:

| Table Name  | Columns                |
|-------------|------------------------|
| ShortLinks  | id (primary key)       |
|             | userID                 |
|             | tags                   |
|             | clicks                 |
|             | url                    |
|             | hashid                 |
|             | project                |
|             | customHashId           |
|             | createdAt              |
|             | params                 |

The database schema includes multiple tables to store various data related to short links, users, and potentially other aspects of the application. Each table has its own set of columns to hold specific information.
