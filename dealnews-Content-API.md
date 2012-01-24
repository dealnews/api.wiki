# Public API Endpoint
The base endpoint for all methods is

    https://ask.dealnews.com

Note that *all* API requests *must* use HTTPS.

# Request Headers

## HTTP Verbs
The dealnews API uses a REST_ish_ style interface. The only HTTP verbs supported are GET and POST. **PUT and DELETE are not supported**.

## Authentication
An API key and message signature is required for access to the dealnews API. The API key is provided by dealnews and the message signature is a HMAC (Hash Message Authentication Code) generated from the request string and your private key (also provided by dealnews). [Here are instructions](http://github.com/dealnews/api/wiki/HMAC-Generation) on how to generate request signatures using your private key.

    GET /some/path
    Authentication: DN your-key-here:message-signature-here

## Return Data Formatting
The desired format of the API output data is specified by providing the Content-Accept header. If this header is not specified, the format will default to application/json. Acceptable formats are JSON, HTML and XML as shown below:

    Content-Accept: application/json

or

    Content-Accept: text/html

or

    Content-Accept: text/xml

# Errors

# Common Request Inputs

# Metadata

## Stores
Get the stores corresponding to today's deals.

   <font color="green">`GET`</font>`/stores`

## Categories
A call to categories will yield a complete list of categories in which we group deals.

    <font color="green">`GET`</font>`/categories`

# Web Content

## Common Inputs
* sort
* cats
* stores
* start
* limit

## Deals

### Today's Deals

    GET /deals

*Sample Call*

    GET /deals/
    Authentication: DN your-key-here:message-signature-here
    Content-Accept: application/json

*Sample Response Header*

    HTTP/1.1 200 OK
    Content-Type: application/json

*Sample Response Body*

    {
        "headline":"Here is some headline text",
        "url":"dealnews.com/url/to/the/deal"
    }

### Extended List of Deals

    GET /deals/all

This request requires specification of one or more of the following options

* cats
* stores
* keywords

## Coupons

    GET /coupons

## Features

    GET /features

# Local Content
Local content can be retrieved by prepending 'local' to any of the calls described above. In addition, locality in the form of a zip code must be appended to the call as well. For example, to retrieve local deals for Huntsville AL, the following call would be made

    GET /local/deals/35806
