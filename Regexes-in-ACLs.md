Describing groups of resources using regexes is very powerful and it can be useful for setting [AccessControl](https://www.w3.org/wiki/WebAccessControl) rules over large sets of resources.
 
[rww-play's WACAuthZ class does](https://github.com/read-write-web/rww-play/blob/901a5250e9e62d101265cdb9a57c36b7f6623bd3/app/rww/ldp/auth/WACAuthZ.scala#L114) shows how easy it is to build a naïve implementation, useful for testing out use cases, but probably too powerful for the main use cases.

The problems with full regexes are:

* different languages have different implementations of regexes
* they can but turing complete I am told

This should not stop one. Regexes are already standardised by the W3C in RDF via the [POWDER spec](https://www.w3.org/TR/powder-dr/), which also provided simpler less powerful vocabularies to enable use cases that did not require the full regex power. So one could invent a simple regular expression based on globbing such as `"/*"` for all resources in a folder, or `"/**"` for all resources in a folder and sub-folders. In the examples below I'll use the well known and overly powerful regexes, and leave the creation of a simpler globbing language for later.

The best way to work out what the simplest language required for regexes in ACLs would be is to document a number of use cases.

# Use cases


## ACLs for all resources on a server

To set access control rules on all resources on a server one could use the following regexp:

```Turtle
[] acl:accessToClass [ acl:regex "https://jack.example/.*" ];
   acl:mode acl:Write, acl:Read;
   acl:agent <card#me> .
```

This can be very useful in allowing one to give read/write access to the owner of a domain in one acl, without needing that acl to be repeated in the acl file for every resource.

## Describing the group of all ACLs

An example given in  [issue 51: Do we need wac:Control](https://github.com/solid/solid/issues/51) is
the following that would allow one to define the class of all acls on a server:

```Turtle
[] acl:accessToClass [ acl:regex "https://jack.example/.*[.]acl" ];
   acl:mode acl:Read;
   acl:agentClass foaf:Agent .
```

This does lead one to the question as to how the client can know what the set of all acls on a server are, given that each server can have a different name for them.
This may be something the server could make available in a `.well-know` space describing the server, by naming the resource.

```Turtle
<#acls> a AclGroup;
    forOrigin <https://jack.example>;
    acl:regex "https://jack.example/.*[.]acl" .
```
