## What is GeoIRI?

![](https://github.com/andrea-perego/geoiri/blob/master/screenshots/geoiri-geometry-multipolygon-example.png)

GeoIRI is an experimental implementation of an URI/IRI space meant to denote arbitrary geometries, in arbitrary coordinate reference systems, by resolvable URI/IRIs.

This work builds upon the pioneering approach adopted by [Ian Davis](http://iandavis.com/) at [PlaceTime.com](http://vocab.org/placetime/) for spatial coordinates, where two-dimensional points in the [WGS84 datum](http://en.wikipedia.org/wiki/World_Geodetic_System) are encoded directly in the relevant URI, which is then resolved to different representations based on HTTP content negotiation.

For instance, the following PlaceTime.com URI

<pre><a href="http://vocab.org/placetime/geopoint/wgs84/X0Y0">http://vocab.org/placetime/geopoint/wgs84/X0Y0</a></pre>

denotes point with 0° of latitude (`Y0`) and 0° of longitude (`X0`) in the WGS84 datum.

Before going in the details of how GeoIRI is implemented, I would like to stress that GeoIRI is meant to give a working example of how to denote geometries by resolvable URIs, and not to propose the best solution for this.

## The GeoIRI Syntax

The idea is to denote geometries by using URI/IRIs encoded based on the following pattern:

<pre>*/<strong>id</strong>/geometry/&lt;<var>CRS</var>&gt;/&lt;<var>string-encoded geometry</var>&gt;</pre>

whereas the corresponding description resources (i.e., the description/encoding of geometries) are denoted by the following URI/IRIs pattern:

<pre>*/<strong>doc</strong>/geometry/&lt;<var>CRS</var>&gt;/&lt;<var>string-encoded geometry</var>&gt;[.&lt;<var>file extension</var>&gt;]</pre>

The different components of the URI patterns above are as follows:

<dl>
<dt><var>CRS</var></dt>
<dd>It denotes the coordinate reference system, expressed by a number corresponding to the EPSG SRID. E.g., value <code>4326</code> will denote EPSG:4326 = WGS84.</dd>
<dt><var>string-encoded geometry</var></dt>
<dd>It denotes a geometry encoded in the <a href="http://en.wikipedia.org/wiki/Well-known_text">Well-Known Text (WKT)</a> format. Spaces in the WKT string can be either %-encoded (i.e., replaced with <code>%20</code>) or replaced with char “<code>_</code>” (<em>underscore</em>). E.g.: the WKT string <code>POINT(0 0)</code> will be encoded either as <code>POINT(0<strong>%20</strong>0)</code> or as <code>POINT(0<strong>_</strong>0)</code>.</dd>
<dt><var>file extension</var></dt>
<dd>It explicitly denotes the specific requested geometry encoding. If omitted, the returned encoding is determined by HTTP content negotiation.</dd>
</dl>

For instance, the following (fake) URI

<pre>http://some.site/geoiri/id/geometry/4326/point(0_40)</pre>

denotes point with 40° of latitude and 0° of longitude (`point(0_40)`) in the WGS84 datum (`4326`).

## Limitations

Using a WKT string to encode a geometry in a URI cannot of course work for too complex geometries (as a polygon with hundreds of vertices), since this will result in an [HTTP 414](http://tools.ietf.org/html/rfc2616#section-10.4.15) error (“Request-URI Too Long”).

In such a case, a number of solutions might be devised. For instance, the service may replace such WKT string with a fixed-length hash value, and store the mapping temporarily. Alternatively, the service may give the user the ability to assign a “name” to such geometry, and store the mapping persistently, for future re-uses. Of course, in both cases the URI will not carry any longer information about the geometry which can be directly used by an agent without resolving the URI itself.

Anyway, as said earlier, the purpose of GeoIRI is more to give a working example of how to denote geometries by resolvable URIs, rather than proposing the best solution for this.

Similarly, the URI patterns proposed above are a simple example of how to organise such URIs.

## Supported Encodings

Currently, GeoIRI can resolve geometry URIs to one of the following encodings:

<table>
<thead>
<tr>
<th>Format</th>
<th>Content type</th>
<th>Extension</th>
</tr>
</thead>
<tbody>
<tr>
<td>HTML</td>
<td><code>text/html</code></td>
<td><code>.html</code></td>
</tr>
<tr>
<td>RDF/XML</td>
<td><code>application/rdf+xml</code></td>
<td><code>.rdf</code></td>
</tr>
<tr>
<td>JSON-LD*</td>
<td><code>application/ld+json</code></td>
<td><code>.jsonld</code></td>
</tr>
<tr>
<td>N3</td>
<td><code>text/n3</code></td>
<td><code>.n3</code></td>
</tr>
<tr>
<td>Turtle</td>
<td><code>text/turtle</code></td>
<td><code>.ttl</code></td>
</tr>
<tr>
<td>N-Triples</td>
<td><code>application/n-triples</code></td>
<td><code>.nt</code></td>
</tr>
<tr>
<td>WKT</td>
<td><code>text/plain</code></td>
<td><code>.txt</code></td>
</tr>
<tr>
<td>GML</td>
<td><code>application/gml+xml</code></td>
<td><code>.gml</code></td>
</tr>
<tr>
<td>GeoJSON</td>
<td><code>application/vnd.geo+json</code></td>
<td><code>.json</code></td>
</tr>
<tr>
<td>KML</td>
<td><code>application/vnd.google-earth.kml+xml</code></td>
<td><code>.kml</code></td>
</tr>
</tbody>
</table>

*JSON-LD is obtained through a call to the [RDF Translator](http://rdf-translator.appspot.com/) API.

## The RDF representation

Since there is currently no “de facto” standard way for representing geometries in RDF, the basic idea is to include any of the most used encodings. Thanks to this, an agent able to understand only a specific subset of the available representation, will be able to find them, and ignore the rest.

More precisely, GeoIRI supports the following RDF representations of a geometry:

*   as GML and WKT literals, as per the [GeoSPARQL specifications](http://www.opengeospatial.org/standards/geosparql).
*   by using the [W3C Lat/Long vocabulary](http://www.w3.org/2003/01/geo/wgs84_pos#) (for points only).
*   by using the [schema.org](http://schema.org/) vocabulary (in particular, by using classes [`schema:GeoCoordinates`](http://schema.org/GeoCoordinates) and [`schema:GeoShape`](http://schema.org/GeoShape)).

In addition to this, if the geometry is a point, the RDF representation also includes:

*   the corresponding URI encoded by using the`geo` URI scheme (see [RFC 5870](http://tools.ietf.org/html/rfc5870))
*   the corresponding URI at [PlaceTime.com](http://placetime.com/)
*   the corresponding URI at [geohash.org](http://geohash.org/)

All the above representations are linked together by using the [`owl:sameAs`](http://www.w3.org/TR/owl-ref/#sameAs-def) property.

The above statements are finally included in an RDF template based on the one used at [reference.data.gov.uk](http://reference.data.gov.uk/). More precisely, the description of a geometry is represented as a [`prv:DataItem`](http://trdf.sourceforge.net/provenance/ns.html#DataItem), and it is linked to all its available distributions—i.e., its different representations/encodings.

Complete examples of RDF representation (serialised as RDF/XML), are available in the [`examples/`](/andrea-perego/geoiri/blob/master/examples/) folder, included in the GeoIRI distribution. E.g., see:

<pre><a href="/andrea-perego/geoiri/blob/master/examples/point(0_0).rdf">http://some.site/geoiri/id/geometry/4326/point(0_0).rdf</a></pre>

## Underlying technologies

<dl>
<dt><a href="http://postgis.refractions.net/">PostGIS</a></dt>
<dd>Used to generate the WKT, GML, GeoJSON, and KML encodings of the geometry, as well as the <a href="http://geohash.org/">geohash.org</a> URI.</dd>
<dt><a href="http://ptlis.net/source/php/content-negotiation/">PHP conNeg library</a></dt>
<dd>Used to manage HTTP content negotiation.</dd>
<dt><a href="http://www.aelius.com/njh/easyrdf/">EasyRdf</a></dt>
<dd>Used to generate the N3, Turtle, and N-Triples RDF serialisations.</dd>
<dt><a href="http://rdf-translator.appspot.com/">RDF Translator</a></dt>
<dd>Used to get the JSON-LD RDF serialisation.</dd>
</dl>