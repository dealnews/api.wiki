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
TBD

# Primary Content (Deals and Coupons)

## Common Inputs
* cats - comma-separated list of category ids
* stores - comma-separated list of store ids
* keywords - comma-separated list of keywords
* sort - one of 'time', 'hottness' or 'expiration'
* start - used for pagination; retrieve data starting at the provided index
* limit - used for pagination; retrieve only the specified number of results

## Deals

### Today's Deals
Retrieve a list of today's deals.

    GET /deal

*Sample Call*

    GET /deal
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

### Current Deals
Retrieve a list of deals which dealnews considers current.

    GET /deal/current

This request requires specification of one or more of the following options

* cats - a comma-separated list of category ids
* stores - a comma-separated list of store ids
* keywords - a comma-separated list of keywords

### Black Friday Deals
Retrieve a list of black friday deals.

    GET /deal/blackfriday

### Deal Details
Retrieve extended details for a deal.

    GET /deal/<deal id>

## Coupons

    GET /coupon

## Local Content
Local content can be retrieved by prepending 'local' to any of the calls described above. In addition, the locale in the form of a zip code must be appended to the call. For example, to retrieve local deals for Huntsville AL, the following call would be made

    GET /local/deals/35806

# Other Stuffs

## Stores

### Stores for Today's Deals
Retrieve a list of stores corresponding to today's deals.

    GET /store

### Stores for Current Deals
Retrieve a list of stores corresponding to deals which dealnews considers current.

    GET /store/current

### All Stores
Retrieve all the stores available.

    GET /store/all

#### Optional Parameters
* lct - only retrieve stores that have been added since the time specified

### Store Details
Retrieve extended details for a store.

    GET /store/<store id>

## Categories

### Categories for Today's Deals
Retrieve a list of categories corresponding to today's deals.

    GET /category

### Categories for Current Deals
Retrieve a list of categories corresponding to deals which dealnews considers current.

    GET /category/current

### All Categories
Retrieve all categories available.

    GET /category/all

### Optional Parameters
* lct - only retrieve stores that have been added since the time specified

## Features

    GET /feature

## Articles

    GET /article

## Manufacturers

    GET /manufacturer

## Sweepstakes

    GET /sweepstake
