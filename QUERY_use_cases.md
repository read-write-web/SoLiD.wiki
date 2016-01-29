This is a wiki page to document use cases where having the server support QUERY may be helpful. See [issue-46](https://github.com/solid/solid/issues/46).

# Use Cases

## Speed up and strengthen data display

In order to build a dynamic application that consumes data, it will often help if the browser only downloads the data it needs to build the display. This would also protect the client from downloading large files when perhaps only a couple of relations are important for its display.

Ideally a browser supporting this would cache the partial data downloaded and know when it needs to fetch more.

motto: Query is to `GET` what `PATCH` is to `PUT` - an optimisation technique

# Verbs

## QUERY


## GET + Body



# Query Languages

List different languages and their pros and cons for different use cases.

## SPARQL Query 

### Limited to one graph

Rww-play implements [QUERY](https://github.com/read-write-web/rww-play/wiki/Curl-Interactions#sparql-queries) supporting SPARQL on one graph only in order to speed up request, though to be really useful it would require the CORS proxy to also support such a QUERY.
