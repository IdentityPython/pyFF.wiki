pyFF tracks [https://datatracker.ietf.org/doc/draft-young-md-query/](https://datatracker.ietf.org/doc/draft-young-md-query/) but adds a couple of extensions that have become useful:

# webfinger

pyFF implements [RFC7033](https://tools.ietf.org/html/rfc7033) - aka webfinger. The pyFF server responds to a webfinger query by returning a JSON-representation of all available resources in the active database. This allows a caller to iterate over all resources (eg to mirror an MDQ structure).

*Example*

The following example assumes a pyFF instance running on port 8000 and that the tool _jq_ is installed.

```bash
$ curl -s http://localhost:8000/.well-known/webfinger | jq
{
  "subject": "http://localhost:8000",
  "expires": ...,
  "links": [
    {
      "rel": "disco-json",
      "href": "http://localhost:8000/entities/"
    },
    {
      "rel": "urn:oasis:names:tc:SAML:2.0:metadata",
      "href": "http://localhost:8000/entities/"
    }
# ... many more entities ...
  ]
}
```
By providing the _rel_ parameter (either set to _disco-json_ or _urn:oasis:names:tc:SAML:2.0:metadata_ it is possible to limit the type of links returned. In the scripts directory a tool _mirror-mdq.sh_ uses this API to mirror an MDQ server to a remote location. This tool is useful to publish a static copy of the resources in a pyFF instance.