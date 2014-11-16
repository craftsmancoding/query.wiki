Using raw SQL is sometimes the only sensible option for retrieving the records you need.  When the Snippet interface starts becoming more trouble than it's worth, it's not the worst idea to write your own query manually.  This is especially true when you need to take advantage of the underlying MySQL functions, e.g. for aggregating data, or converting dates.  Reporting queries often require more than the straight-forward joins.

This page centers around what you can do with the `&_sql` parameter.

```php
[[Query? &_sql=`SELECT NOW()`]]
````