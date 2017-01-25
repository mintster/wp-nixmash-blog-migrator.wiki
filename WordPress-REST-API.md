For some time WordPress has made a practice of stripping &lt;P /&gt; tags from blog post content stored in `wp_posts.post_content.` That's problematic when displaying content in other blog engines like **NixMash Spring Blog Engine.** To obtain the complete HTML of the post content we use the WordPress REST API to retrieve the Post Rendered content.

To make this really simple we're using Kamran Zafar's [Spring Client for the WordPress REST API.](https://github.com/kamranzafar/spring-wpapi) (Thank you, Kamran!) He wrote a blog post on using it [found here.](https://kamranzafar.org/2016/08/08/spring-boot-and-wordpress-integration/) though the README is sufficiently through in configuring it with **WP Migrator.**

As mentioned elsewhere, make sure the URL you point to for retrieving rendered post content uses an identical database as your WordPress Origination MySQL Database. You can point your WP REST API to *http://production.com*, but your WordPress database can be on *http://localhost:3306/wordpressdb.* As long as the two databases are identical, we're good.


