

The [library registry](LibraryRegistry) presents a public API for clients that are trying to match library patrons with libraries that serve them.

All documents served by the library registry are OPDS 2 feeds, though the registry makes use of some extensions. Templated links are specified as per [RFC 6570](https://tools.ietf.org/html/rfc6570).

# Representation formats

Apart from the registration endpoint (which is covered elsewhere), all documents served by the library registry will either be [problem detail documents](https://tools.ietf.org/html/rfc7807) or [OPDS 2.0 catalogs](https://drafts.opds.io/opds-2.0).

## Extensions to OPDS 2.0

To express the special capabilities of the library registry we had to define a number of extensions to OPDS 2.0.

### The `catalogs` role

OPDS catalogs are designed to talk about publications, but the library registry doesn't have any books of its own. Instead, it talks about _other OPDS catalogs_. 

The `catalogs` collection role contains a list of information about other OPDS catalogs. Each entry in the collection may have a `metadata` object and a `links` collection.

### The `library_type` property

The `library_type` property may be present in an OPDS entry's `metadata`. It represents one or more special categories to which a library belongs. These values are drawn from the following controlled vocabulary (to be updated here as necessary):

* `local` - A library that serves a small geographic 
* `county` - A library that serves an entire county (in a country like the US or UK that has counties).
* `state` - A library that serves a state (in a country like the US or Australia that has states).
* `province` - A library that serves a province (in a country like Canada that has provinces).
* `national` - A library that serves an entire nation.
* `universal` - A library that serves everyone, without geographic restriction.

### The `distance` property

The `distance` property may be present in an OPDS entry's `metadata`. It represents the distance, if known, between a library's service area and the geographic point found in `location`. It is used [as defined by schema.org](https://schema.org/distance). It is a [property of type Distance](https://schema.org/Distance) and its value is always given in kilometers, e.g. `301 km`.

If `location` is not provided, the `distance` property will not be present. It may also be omitted for a library where "distance to the library's coverage area" doesn't make sense as a concept -- e.g. the Internet Archive.

# Endpoints

## Root endpoint

The root endpoint is an OPDS 2 feed that contains no catalogs. It contains one templated link to each of the other endpoints. Each link is given an appropriate link relation.

## Registration endpoint

This endpoint is unusual in that it's used not by clients trying to match people to libraries, but by library circulation servers that want to participate in that matchmaking process. The link relation is `register` and the protocol is described [here](https://github.com/NYPL-Simplified/Simplified/wiki/LibraryRegistry#syncing).

## Proximity endpoint

The proximity endpoint is used to find libraries near a provided geographic point.

### Link relation

TBD.

### Link template

```
/nearby{?location,stage}
```

#### Template variables

* `location` - Required. A comma-separated pair of numbers to be interpreted as a point of latitude and longitude. As an example, `40.7769,-73.9813` refers to a point on New York's Upper West Side. Latitude and longitude may be specified to any precision, but the library registry will interpret `40,-73` as a point (off the coast of New Jersey) rather than an area.
* `stage` - Optional. This should either be `production` or `all`. If `production`, only libraries currently in the production stage will be considered for inclusion. If `all`, all libraries will be considered for inclusion. The default is `production`.

### Examples

* `/nearby?location=40.7769,-73.9813`
* `/nearby?location=29.7,-95.3&stage=all`

### Representation

The representation is an OPDS 2 feed that uses the custom "catalogs" role to link to other OPDS servers. You should expect a feed that contains 3-5 entries.

## Search endpoint

The search endpoint is used to find libraries that are the most appropriate matches for a human-entered search term.

### Link relation

`search`

### Link template

```
/search{?q,location,stage}
```

#### Template variables

* `q` - Required. A human-entered search query.
* `location` - Optional. The current location of the human user. As with `location` in the proximity endpoint, the value must be a latitude/longitude pair.
* `stage` - Optional. The same meaning as in the proximity endpoint.

### Examples

* `/search?location=45,-122&q=Springfield`
* `/search?location=41,-87&q=springfield&stage=all`
* `/search?q=Springfield`
* `/search?q=Springfield,%20IL`
* `/search?q=chicago`
* `/search?q=11106`
* `/search?q=texas&stage=all`
* `/search?q=springfield%20public%20libary`
* `/search?q=bpl&stage=production`
* `/search?q=Internet%20Archive`
* `/search?q=broward%20county`
* `/search?q=jessie%20m%20smith%20memorial`
* `/search?q=asdfasdfasdfasdf`
* `/search?q=library`

### Representation

The representation is an OPDS 2 feed that uses the custom `catalogs` role to link to other OPDS servers. You should expect a feed that contains 3-5 entries, though there may be significantly more. The most appropriate matches will be transmitted in a single feed; there is no pagination.

