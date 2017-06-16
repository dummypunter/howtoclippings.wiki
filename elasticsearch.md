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

```
# mkdir /home/elastic

# chown elasticsearch:elasticsearch /home/elastic

# curl -0 -v -X POST 'localhost:9200/_snapshot/backup' \
> -H "Expect:" \
> -H 'Content-Type: text/json; charset=utf-8' \
> -d @- << EOF
> {
>     "type": "fs",
>     "settings": {
>       "compress": true,
>       "location": "/home/elastic/data"
>     }
> }
> EOF
* About to connect() to localhost port 9200 (#0)
*   Trying 127.0.0.1... connected
* Connected to localhost (127.0.0.1) port 9200 (#0)
> POST /_snapshot/backup HTTP/1.0
> User-Agent: curl/7.19.7 (x86_64-redhat-linux-gnu) libcurl/7.19.7 NSS/3.21 Basic ECC zlib/1.2.3 libidn/1.18 libssh2/1.4.2
> Host: localhost:9200
> Accept: */*
> Content-Type: text/json; charset=utf-8
> Content-Length: 102
>
* HTTP 1.0, assume close after body
< HTTP/1.0 200 OK
< Content-Type: application/json; charset=UTF-8
< Content-Length: 21
<
* Closing connection #0
{"acknowledged":true}

# curl -XGET 'localhost:9200/_snapshot' | python -m json.tool
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0    87    0    87    0     0  42793      0 --:--:-- --:--:-- --:--:--     0
{
    "backup": {
        "settings": {
            "compress": "true",
            "location": "/home/elastic/data"
        },
        "type": "fs"
    }
}


To install plugin:

- create symlink for java and put it in /sbin
- download the zip file

```
# cd /usr/share/elasticsearchcd /usr/share/elasticsearch

# ./bin/plugin -i migration -u file:///home/user/elasticsearch-migration-1.19.zip
```

```
# curl -0 -v -X PUT 'localhost:9200/_snapshot/backup/snapshot_1?wait_for_completion=true'
* About to connect() to localhost port 9200 (#0)
*   Trying 127.0.0.1... connected
* Connected to localhost (127.0.0.1) port 9200 (#0)
> PUT /_snapshot/backup/snapshot_1?wait_for_completion=true HTTP/1.0
> User-Agent: curl/7.19.7 (x86_64-redhat-linux-gnu) libcurl/7.19.7 NSS/3.21 Basic ECC zlib/1.                                2.3 libidn/1.18 libssh2/1.4.2
> Host: localhost:9200
> Accept: */*
>
* HTTP 1.0, assume close after body
< HTTP/1.0 200 OK
< Content-Type: application/json; charset=UTF-8
< Content-Length: 12103
<
{"snapshot":{"snapshot":"snapshot# curl -0 -v -X PUT 'localhost:9200/_snapshot/backup/snapshot_1?wai                                t_for_completion=true'
* About to connect() to localhost port 9200 (#0)
*   Trying 127.0.0.1... connected
* Connected to localhost (127.0.0.1) port 9200 (#0)
> PUT /_snapshot/backup/snapshot_1?wait_for_completion=true HTTP/1.0
> User-Agent: curl/7.19.7 (x86_64-redhat-linux-gnu) libcurl/7.19.7 NSS/3.21 Basic ECC zlib/1.                                2.3 libidn/1.18 libssh2/1.4.2
> Host: localhost:9200
> Accept: */*
>
* HTTP 1.0, assume close after body
< HTTP/1.0 200 OK
< Content-Type: application/json; charset=UTF-8
< Content-Length: 12103
<
{"snapshot":{"snapshot":"snapshot
...
```

