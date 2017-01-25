**Wp Migrator** was designed to migrate the blog *of a single developer.* 

All WordPress blog posts are assumed to have *the `post_author` of [1].* You may have to update the `post_author` field to [1] if not already set. 

Only ***PUBLISHED*** ***POSTS*** are migrated. *WordPress Pages are NOT migrated.*

Only ***POSTS*** are migrated. *Comments are NOT migrated,* since the **NixMash Spring Blog Engine** does not support comments and there are no plans to support comments in the future.

A default User with `user_id` of [1] is *CREATED* in the NixMash Spring destination database. In other words, no author information from the WordPress database is migrated. And because the password encryption is different between WordPress and NixMash Spring is different, the encrypted default password is "password."

