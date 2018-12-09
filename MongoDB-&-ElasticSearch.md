### Start MongoDB cluster (for replica `earth-1`): 
 `sudo mongod --replSet earth-1 & > /dev/null &`

### Replicate indices from MongoDB into ElasticSearch:
` /usr/local/bin/mongo-connector -m localhost:27017 -t localhost:9200 -d elastic2_doc_manager -a vpg -p vpgtech -v -n vpgt.overview,vpgt.specifications`



---------------------------------------------------------------------------------------
### Reference:
- [Guide](https://medium.com/@xoor/indexing-mongodb-with-elasticsearch-2c428b676343)
- [mongo-connector](https://github.com/yougov/mongo-connector/blob/2.5.1/README.rst#installation)

