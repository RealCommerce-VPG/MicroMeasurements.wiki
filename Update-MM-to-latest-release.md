Note: Before upgrade, need to understand from PM what has changed exactly.
Usually, code and Drupal main DB gets updated. Mongo and PCA lookup changes are more rear.

MM folder:
- Dev, STG: `/var/www/html/mm_latest`
- PROD: `/var/www/html/mm`

### Code update:

1. `cd` to MM folder.
2. Run `update.sh`


### DBs update:

- Drupal main DB:
1. SQL dump source (usually Monarch web server) with Drush: `drush sql-dump > mm.sql`
2. Restore on MM environment: `drush sql-cli < mm.sql`

- Mongo DB:
1. Export `overview` and `specifications` collections on source.
2. Import `overview` and `specifications` collections on target.

- PCA lookup:
Note: PCA lookup DB serves all projects. DEV and PROD DBs got different table structure.
Therefore, only MM related tables should be moved.
1. SQL dump source with Drush: `drush sql-dump --database=pca_lookup > pca.sql`
2. Edit `pca.sql`, so only commands for MM tables remain.
3. Restore on MM environment: `drush sql-cli --database=pca_lookup < pca.sql`