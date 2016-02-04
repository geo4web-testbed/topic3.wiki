
# Performance & data compactness

## Geo feature size

Complex geo features provided by base registries (like [multi polygons](http://geojson.org/geojson-spec.html#multipolygon)) are often very accurate.
Especially when querying feature collections, this results in very large response payloads
eating up bandwidth and causing slow response times. For web applications, these
payload sizes are unacceptable and will cause applications to become slow or unresponsive.

There are several solutions to overcome this issue:

### Compression

Compression is an easy way to achieve reduction of the response payload size.
While this will speed up the transfer of the data from the server to the client,
the data still needs to be uncompressed and loaded into memory within the browser of app.

#### HTTP compression

HTTP compression is a capability that can be built into web servers and web clients
to improve transfer speed and bandwidth utilization. The most common compression
schemes include [Gzip](https://nl.wikipedia.org/wiki/Gzip) and [Deflate](https://nl.wikipedia.org/wiki/Deflate).

Gzip is a (de-)compression utility using [Lempel-Ziv coding (LZ77)](https://en.wikipedia.org/wiki/LZ77_and_LZ78)
and is broadly used by webservers like [Apache](http://httpd.apache.org/docs/2.2/mod/mod_deflate.html)
and [Nginx](http://nginx.org/en/docs/http/ngx_http_gzip_module.html) to compress
response payloads without the risk of data loss.

In order to receive a gzip-encoded response the client must set an
[`Accept-Encoding`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Content_negotiation#The_Accept-Encoding_header) request header. Here is an example of a properly formed HTTP header for enabling
Gzip compression:

```
Accept-Encoding: gzip
```

#### TopoJSON

[TopoJSON](https://nl.wikipedia.org/wiki/TopoJSON) is an extension of GeoJSON that
encodes topology. Rather than representing geometries discretely, geometries in
the TopoJSON format are stitched together from shared line segments called *arcs*.
Arcs are sequences of points, while line strings and polygons are defined as sequences
of arcs. Each arc is defined only once, but can be referenced several times by
different shapes, thus reducing redundancy and decreasing the payload size.

Besides GeoJSON, TopoJSON supports other source formats like ESRI shapefiles and CSV.
It is also capable of simplifying geo features, a topic we will cover in the next
section. Similar to HTTP compression, TopoJSON needs to be decompressed before the data
can be used. Since TopoJSON performs compression at another level than HTTP, these two
compression methods can be used in conjunction to return the smallest payload possible.

### Reduce precision

[Ramer–Douglas–Peucker algorithm (RDP)](https://en.wikipedia.org/wiki/Ramer%E2%80%93Douglas%E2%80%93Peucker_algorithm)

[Visvalingam’s algorithm](http://bost.ocks.org/mike/simplify/)

### Cluster

[Geohash](https://en.wikipedia.org/wiki/Geohash)

[Quadtree](https://en.wikipedia.org/wiki/Quadtree)


## Number of features can be very large

### Aggregate

[Distance](https://www.elastic.co/guide/en/elasticsearch/reference/2.x/search-aggregations-bucket-geodistance-aggregation.html)

[Geohash](https://www.elastic.co/guide/en/elasticsearch/reference/2.2/search-aggregations-bucket-geohashgrid-aggregation.html)

## Geo services tend to be slow

### Serve from (fast) index

[Elasticsearch](https://www.elastic.co/products/elasticsearch)
