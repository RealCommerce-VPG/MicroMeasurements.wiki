### Drupal site - default DB:

- On both sites (under `/var/www/html/[site folder]`), install Drush 8.1.6: 
`sudo composer require drush/drush:8.1.6`
- On Source site, backup DB: 
`sudo /var/www/html/[site folder]/vendor/drush/drush/drush sql-dump --data-only --extra='--replace --skip-comments' > /tmp/mm.sql`
- Move `mm.sql` to Target site, `/tmp` folder.
- On target site, import DB: `/var/www/html/[site folder]/vendor/drush/drush/drush sql-cli < /tmp/mm.sql`
- Flash caches.

Reference: [MySqlDump](https://dev.mysql.com/doc/refman/5.5/en/mysqldump.html)


### Drupal site - PCA DB:

- On Source site, backup DB: 
`sudo /var/www/html/[site folder]/vendor/drush/drush/drush sql-dump --data-only --database=pca_lookup --extra='--replace --skip-comments' > /tmp/pca_lookup.sql`
- Move `pca_lookup.sql` to Target site, `/tmp` folder.
- On target site, import DB: `/var/www/html/[site folder]/vendor/drush/drush/drush sql-cli < /tmp/pca_lookup.sql`

Reference: [MySqlDump](https://dev.mysql.com/doc/refman/5.5/en/mysqldump.html)

### MongoDB:

?

Reference: [MongoDB backup and restore](https://docs.mongodb.com/manual/tutorial/backup-and-restore-tools/)