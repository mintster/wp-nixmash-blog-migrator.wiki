WordPress is big on converting simple HTML unicodes to big HTML Code Numbers. Instead of `&#39;` for a simple Single Quote, WordPress inserts the right single quotation mark, or `&#8217;`. This can cause problems saving data in MySQL depending on your Character Set and Collation setting.

**Wp-Migrator** was developed with `MariaDB 10.0.29`, a Character Set of `utf8mb4` and Connection Collation of `utf8mb4_general_ci.` This threw an exception on entering these higher range of Unicode characters popular with WordPress. The exception thrown in the Migrator application looked like this.

![MySQL Exception](http://nixmash.com/x/pics/github/wpspring0125d.png)  

This was due to MySQL Encoding problems. It would be preferred if your NixMash Spring destination database has the following Collation Variables.

![Collation Settings](http://nixmash.com/x/pics/github/wpspring0125c.png)  

That isn't required, however, as configuring a database Character Set and Collation might not be desired. To resolve the WordPress Unicode character issue, the following CHARSET and COLLATION settings are added to the `CREATE POSTS` Schema.

![Posts](http://nixmash.com/x/pics/github/wpspring0125e.png)  

If you're using an older version of MySQL that doesn't support `UTF8MB4` then `UTF8` will do the job.