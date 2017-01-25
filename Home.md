The WordPress to NixMash Spring Migrator came about because the Blogging Engine in [NixMash Spring](https://github.com/mintster/spring-data) was capable of standing on its own. WordPress is the most popular blogging engine in the land, and it's awesome, but PHP? We're Java Developers. 

We figured there were other Java Spring Developers who blog and who like the idea of using a blogging engine built with Java and Spring Boot. If they wanted to move to the **NixMash Spring Blog Engine** we wanted to make sure they had an easy migration path from WordPress.

>Currently the NixMash Spring MySQL Database produced by **WP Migrator** cannot be wired-up to a fresh [NixMash Spring](https://github.com/mintster/spring-data) instance and run successfully. We are in the process of paring down **NixMash Spring** to create a separate **NixMash Spring Blog Engine** application. That application should be available soon and will be announced here, on **NixMash Spring** and elsewhere with additional use information.

What **WP Migrator** does is take the existing WordPress database shown at bottom and populates a new database with the schema shown at the top.

![The Migration](http://nixmash.com/x/pics/github/wpspring0125f.png)  
