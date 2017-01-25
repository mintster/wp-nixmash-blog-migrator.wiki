*Here are steps for configuring* ***WP Migrator***

##MySQL Configuration: SQL SCRIPTS

There are two installation SQL Scripts located in `/install/mysql.` **mysql.setup** is executed in AN EMPTY MySQL database which is the NixMash Spring DESTINATION database. Please note the "empty" in caps. Every time you launch the application you'll want to execute **mysql.setup** in your MySQL database to avoid duplicates and JPA exceptions.

###H2 Destination Database for Testing

**WP Migrator** uses two Spring Profiles: *mysql* and *h2.* The destination database for testing is an H2 Database and is rebuilt with each testing launch. So there's no need to re-clean the destination. The H2 `h2data.sql` and `h2schema.sql` scripts used for testing are located in `/test/resources/db.`

###WordPress Source MySQL Database

You may want to duplicate your WordPress blog and database locally for the migration. It's not necessary though. It is essential to remember that THE WORDPRESS API URL DATASOURCE IS IDENTICAL TO THE WORDPRESS MYSQL DATABASE used in the migration. *More on the WordPress API in a bit.*

##Application.properties Configuration

**Wp Migrator** uses separate `application.properties` files for development and testing. Here is the area in each you'll want to update.

![application.properties](http://nixmash.com/x/pics/github/wpspring0125b.png) 

You'll update `wpapi.host` to point to your WordPress blog domain. This is used by the WordPress REST API. The `blogger...` properties are for your NixMash Spring blogger account. Then update the two `datasource.url` values to reflect your WordPress origination and NixMash Spring destination databases.

***Please note:*** *The default account password will be "password" which you will change in the NixMash Spring Blog Engine before going live.*


