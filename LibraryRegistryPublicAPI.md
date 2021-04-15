The [library registry](LibraryRegistry) presents a public API for clients that are trying to match library patrons with libraries that serve them.

All documents served by the library registry are OPDS 2 feeds, though the registry makes use of some extensions. Templated links are specified as per [RFC 6570](https://tools.ietf.org/html/rfc6570).

# Root endpoint

The root endpoint is an OPDS 2 feed that contains no catalogs. It contains one templated link to each of the other endpoints. Each link is given an appropriate link relation.

# Registration endpoint

This endpoint is unusual in that it's used not by clients trying to match people to libraries, but by library circulation servers that want to participate in that matchmaking process. The link relation is `register` and the protocol is described [here](https://github.com/NYPL-Simplified/Simplified/wiki/LibraryRegistry#syncing).

# Proximity endpoint

The proximity endpoint is used to find libraries near a provided geographic point.

## Link relation

TBD.

## Link template

```
/nearby{?location,stage}
```

### Template variables

* `location` - Required. A comma-separated pair of numbers to be interpreted as a point of latitude and longitude. As an example, `40.7769,-73.9813` refers to a point on New York's Upper West Side. Latitude and longitude may be specified to any precision, but the library registry will interpret `40,-73` as a point (off the coast of New Jersey) rather than an area.
* `stage` - Optional. This should either be `production` or `all`. If `production`, only libraries currently in the production stage will be considered for inclusion. If `all`, all libraries will be considered for inclusion. The default is `production`.

## Examples

* `/nearby?location=40.7769,-73.9813`
* `/nearby?location=29.7,-95.3&stage=all`

## Representation

The representation is an OPDS 2 feed that uses the custom "catalogs" role to link to other OPDS servers. You should expect a feed that contains 3-5 entries.

# Search endpoint

The search endpoint is used to find libraries that are the most appropriate matches for a human-entered search term.

## Link relation

`search`

## Link template

```
/search{?q,location,stage}
```

### Template variables

* `q` - Required. A human-entered search query.
* `location` - Optional. The current location of the human user. As with `location` in the proximity endpoint, the value must be a latitude/longitude pair.
* `stage` - Optional. The same meaning as in the proximity endpoint.

## Examples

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

## Representation

The representation is an OPDS 2 feed that uses the custom "catalogs" role to link to other OPDS servers. You should expect a feed that contains 3-5 entries, though there may be significantly more. The most appropriate matches will be transmitted in a single feed; there is no pagination.

