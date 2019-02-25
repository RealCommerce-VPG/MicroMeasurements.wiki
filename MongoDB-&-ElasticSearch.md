### Start MongoDB cluster (for replica `earth-1`): 
 `sudo mongod --replSet earth-1 & > /dev/null &`

### Import MongoDB record into specific collection of specific DB:
`mongoimport --db dbName --collection collectionName --file /path/to/file.json`

### Replicate indices from MongoDB into ElasticSearch:
- For VPGT:
` /usr/local/bin/mongo-connector -m localhost:27017 -t localhost:9200 -d elastic2_doc_manager -a vpg -p vpgtech -v -n vpgt.overview,vpgt.specifications`
- For BLH:
` /usr/local/bin/mongo-connector -m localhost:27017 -t localhost:9200 -d elastic2_doc_manager -a vpg -p vpgtech -v -n blh.overview,blh.specifications`

Note: Output is logged into `~/mongo-connector.log`

### ES queries examples:
`curl http://localhost:9200/_cat/indices`
`curl http://localhost:9200/_cat/nodes`
```
curl -XGET 'localhost:9200/blh/overview/_search?from=10&size=100' -d '
{
    "query" : {
        "match_all" : {}
    }
}'
```
- Index data: `http://[ES server ip]:9200/[index name]`. 
For example: `http://prod-auth:9200/vpgt`
- Search for string throughout all index: `http://[ES server ip]:9200/[index name]/_search?q=[some string]`
For example: `http://prod-auth:9200/vpgt/_search?q=1004`
- Search for string on specific param: `http://[ES server ip]:9200/[index name]/_search?q=[param name]:[some string]`
For example: `http://prod-auth:9200/vpgt/_search?q=name:KSR`

[Useful guide](https://dzone.com/articles/23-useful-elasticsearch-example-queries)

### Rename collection:
```
[avaitsman@ip-172-31-32-32 ~]$ mongo
MongoDB shell version: 2.6.12
earth-1:PRIMARY> use mm
switched to db mm
earth-1:PRIMARY>  db.specifications.renameCollection('old_specifications')
```

---------------------------------------------------------------------------------------
### Reference:
- [Guide](https://medium.com/@xoor/indexing-mongodb-with-elasticsearch-2c428b676343)
- [mongo-connector](https://github.com/yougov/mongo-connector/blob/2.5.1/README.rst#installation)

