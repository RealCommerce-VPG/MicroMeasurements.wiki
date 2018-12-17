### Drupal site - default DB:

- On both sites verify/install Drush 8.1.6: `sudo composer require drush/drush:8.1.6`
- Backup source: 
 ** `drush sql-dump --data-only --extra='--replace --skip-comments' > mm.sql`**
- Restore target site, import DB: 
  **`drush sql-cli < mm.sql`**
- Flash caches.

Reference: [MySqlDump](https://dev.mysql.com/doc/refman/5.5/en/mysqldump.html)


### Drupal site - PCA DB:

- On both sites verify/install Drush 8.1.6: `sudo composer require drush/drush:8.1.6`
- Backup source: 
**  `drush sql-dump --data-only --database=pca_lookup --extra='--replace --skip-comments' > pca.sql`**
- Restore target site, import DB: 
**  `drush sql-cli --database=pca_lookup < pca.sql`**
- Flash caches.

Note: PCA lookup is static table that my change when data is imported into Mongo.
Therefore, it can be transferred as a whole (without the **--extra='--replace'**).

Reference: [MySqlDump](https://dev.mysql.com/doc/refman/5.5/en/mysqldump.html)

### MongoDB:

Use Mongo CLI.

Reference: [MongoDB backup and restore](https://docs.mongodb.com/manual/tutorial/backup-and-restore-tools/)