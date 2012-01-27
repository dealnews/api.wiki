# Public API Endpoint
The base endpoint for all methods is

    https://ask.dealnews.com

Note that *all* API requests *must* use HTTPS.

# Request Headers

## HTTP Verbs
The dealnews API uses a REST_ish_ style interface. The only HTTP verbs supported are GET and POST. **PUT and DELETE are not supported**.

## Authentication
This is based on the [Amazon S3 Authentication](http://docs.amazonwebservices.com/AmazonS3/latest/dev/S3_Authentication2.html) model.

An API key and message signature are required for access to the dealnews API. The API key is provided by dealnews and the message signature is a HMAC (Hash Message Authentication Code) generated from the request string and your private key (also provided by dealnews). [Here are instructions](http://github.com/dealnews/api/wiki/HMAC-Generation) on how to generate request signatures using your private key.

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

# Primary Content - Deals, Coupons and Black Friday Ads

## Common Inputs
* cats - comma-separated list of category ids
* stores - comma-separated list of store ids
* mfgs - comma-separated list of manufacturer ids
* keywords - comma-separated list of keywords
* sort - one of 'time', 'hottness' or 'expiration'
* start - used for pagination; retrieve data starting at the provided index
* limit - used for pagination; retrieve only the specified number of results
* refcode_extension - this value will be appended to your refcode in the provided deal or coupon links

## Deals

### Deal Specific Inputs

* price

### <font color="green">Today's Deals</font>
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
        ...
    }

### <font color="green">Current Deals</font>
Retrieve a list of deals which dealnews considers current.

    GET /deal/current

This request requires specification of at least one of the following options

* cats
* stores
* mfgs
* keywords

### <font color="green">Editor's Choice Deals</font>
Retrieve a list of the editor's choice deals.

    GET /deal/choice

### <font color="green">Exclusive Deals</font>
Retrieve a list of deals which dealnews considers exclusive.

    GET /deal/exclusive

### <font color="green">Deal Details</font>
Retrieve extended details for a deal.

    GET /deal/<deal id>

### <font color="green">Local Deals</font>
Local deals can be retrieved by prepending 'local' to the deal API call. In addition, the locale in the form of a zip code must be appended to the call.

    GET /local/deal/<zip code>

## Coupons

### <font color="green">Coupons</font>
Retrieve a list of coupons.

    GET /coupon

### <font color="green">Coupon Details</font>
Retrieve extended details for a coupon.

    GET /coupon/<coupon id>

## Black Friday Ads

### Black Friday Ad Inputs

* price
* year

### <font color="green">Black Friday Ads</font>
Retrieve a list of black friday ads.

    GET /blackfriday

### <font color="green">Editor's Choice Black Friday Ads</font>
Retrieve a list of the editor's choice black friday ads.

    GET /blackfriday/choice

### <font color="green">Black Friday Ad Details</font>
Retrieve extended details on a black friday ad.

    GET /blackfriday/<ad id>

# Other Stuffs

## Stores

### <font color="green">Stores for Today's Deals</font>
Retrieve a list of stores corresponding to today's deals.

    GET /store

### <font color="green">Stores for Current Deals</font>
Retrieve a list of stores corresponding to deals which dealnews considers current.

    GET /store/current

### <font color="green">All Stores</font>
Retrieve all the stores available.

    GET /store/all

#### Optional Parameters
* lct - only retrieve stores that have been added since the time specified

### <font color="green">Black Friday Stores</font>
Retrieve a list of stores with black friday ads.

    GET /store/blackfriday

### <font color="green">Store Details</font>
Retrieve extended details for a store.

    GET /store/<store id>

## Categories

### <font color="green">Categories for Today's Deals</font>
Retrieve a list of categories corresponding to today's deals.

    GET /category

### <font color="green">Categories for Current Deals</font>
Retrieve a list of categories corresponding to deals which dealnews considers current.

    GET /category/current

### <font color="green">All Categories</font>
Retrieve all categories available.

    GET /category/all

### Optional Parameters
* lct - only retrieve stores that have been added since the time specified

### <font color="green">Black Friday Categories</font>
Retrieve a list of categories with black friday ads.

    GET /category/blackfriday

## Manufacturers

    GET /manufacturer

## Features

### <font color="green">Feature Articles</font>
Retrieve a list of our feature articles

    GET /feature

### <font color="green">Feature Article Details</font>
Retrieve extended details for a feature article

    GET /feature/<feature id>

## Sweepstakes

    GET /sweepstake
