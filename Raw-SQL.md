Using raw SQL is sometimes the only sensible option for retrieving the records you need.  When the Snippet interface starts becoming more trouble than it's worth, it's not the worst idea to write your own query manually.  This is especially true when you need to take advantage of the underlying MySQL functions, e.g. for aggregating data, or converting dates.  Reporting queries often require more than the straight-forward joins.

This page centers around what you can do with the `&_sql` parameter, for example:

```php
[[Query? &_sql=`SELECT NOW()`]]
````

## Limit and Offset

Although the intention of the `&_sql` parameter is to allow you to execute an explicit SQL query, the `&_limit` and `&_offset` parameters are still evaluated because they are so commonly used for pagination.  If they are present, they **will cause LIMIT and/or OFFSET clauses to be appended to your query!**

For example:

```php
[[Query? &_sql=`SELECT * FROM modx_site_snippets` &_limit=`3` &_offset=`2`]]
````

Would result in a query like this:

```
SELECT * FROM modx_site_snippets LIMIT 3 OFFSET 2
```