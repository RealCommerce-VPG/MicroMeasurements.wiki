In `.htaccess`, add on top:

```
<Limit GET HEAD POST>
  Order Deny,Allow
  Deny from all
  Allow from [ip address]
</Limit>
```
