Upgrade Elasticsearch

Elasticsearch version:

```
$ curl -XGET 'localhost:9200'
{
  "status" : 200,
  "name" : "ossec-vm",
  "version" : {
    "number" : "1.3.1",
    "build_hash" : "2de6dc5268c32fb49b205233c138d93aaf772015",
    "build_timestamp" : "2014-07-28T14:45:15Z",
    "build_snapshot" : false,
    "lucene_version" : "4.9"
  },
  "tagline" : "You Know, for Search"
}
```

The data are stored in `/var/lib/elasticsearch/ossec`

Backup data:

