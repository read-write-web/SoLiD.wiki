# Use Case

I have a simple foaf-browser application that can produce a public key using [Http-Signature](https://github.com/solid/solid-spec/issues/52) ((but this issue would be the same were I to use webid-rsa)). I can't really test it without saving that key. So I need a space for the application to save that key which can then identify the application when used by that browser.

This use case comes in two stages:

### A. Save Key

1) find the LDPC workspace (from the foaf profile) where each application can create its storage LDPC
2) create  an LDPC there which it can control
3) initially just place its public key in there so that it can authenticate as that app to that workspace
4) Be able to set the ACLs there for the app, so that for example only apps from that origin when used by that user are able to change the key there.

I imagine that the application as running in that browser will be able to remember its storage space by saving the key in IndexDB.

### B. Re-Discovery

But if the application runs in a different browser it will then need to start the procedure from scratch to find that storage space LDPC used by the previous browser. It will also need to be able to add a new key for that browser, and be given the same rights there as the app running in the first browser. How should that work?

# Protocol Sequence

Here is an initial idea of how this should work.

### Save Key

1) find ldpc "workspace" by following `ws:storage` link in webid profile. If it contains something like this:

```Turtle
@prefix ws: <https://www.w3.org/ns/pim/space#> .
<#me> ws:storage </apps/> .
```

2) Two options:
 - `POST` to </apps/> with `Slug` header "rww-foaf"
 - `PUT` to </apps/rww-foaf/> with correct headers 

3) Two options as above, to create content send the key graph using either
 - `POST` to </apps/rww-foaf/> with Slug "key"
 - `PUT` to </apps/rww-foaf/key> 

4) 
