# Router Tests

## POST Response

> The Location response-header field is used to redirect the recipient to a location other than the Request-URI for completion of the request or identification of a new resource. For 201 (Created) responses, the Location is that of the new resource which was created by the request. For 3xx responses, the location SHOULD indicate the server's preferred URI for automatic redirection to the resource. The field value consists of a single absolute URI.

       Location       = "Location" ":" absoluteURI
> An example is:

       Location: http://www.w3.org/pub/WWW/People.html
      Note: The Content-Location header field (section 14.14) differs
      from Location in that the Content-Location identifies the original
      location of the entity enclosed in the request. It is therefore
      possible for a response to contain header fields for both Location
      and Content-Location. Also see section 13.10 for cache
      requirements of some methods.

[Method Definitions](https://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html)

[Status Code Definitions](https://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html)

## `GET` Routes
* Valid Request
  * expect `200` status code.
  * expect correct property values.
* Nonexistent Id
  * expect `404` status code.
* Unauthorized Request
  * expect `401` status code.
## `PUT` Routes
* Valid Request
  * expect `200` status code.
  * expect updated property values.
* Unauthorized Request
  * expect `401` status code.
* Nonexistent Id
  * expect `404` status code.
* Invalid Data
  * expect `400` status code.
## `POST` Routes
* Valid Request
  * expect `201` status code.
  * expect a location header containing the newly created resource's URI.
* Unauthorized Request
  * expect `401` status code.
* Nonexistent Id
  * expect `404` status code.
* Invalid Data
  * expect `400` status code.
## `DELETE` Routes
* Valid Request
  * expect `204` status code.
  * expect updated property values.
* Unauthorized Request
  * expect `401` status code.
* Nonexistent Id
  * expect `404` status code.
## `TEST` Directory Structure
```
test\
  lot\
    get-test.js
    put-test.js
    post-test.js
    delete-test.js
```

     

