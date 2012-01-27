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
* cats - Comma-separated list of category ids
* stores - Comma-separated list of store ids
* mfgs - Comma-separated list of manufacturer ids
* keywords - Comma-separated list of keywords
* sort - Sort the results. Valid values are 'time', 'hottness' or 'expiration'.
* start - Used for pagination; retrieve data starting at the provided index.
* limit - Used for pagination; retrieve only the specified number of results.
* refcode_extension - A dash and this value will be appended to your referral code in the provided deal or coupon links. For example, if the partner's referral code is 'REFCODE' and this value is 'toolbar', the resulting custom referral code will be 'REFCODE-toolbar'.

## Deals

### Deal Specific Inputs

* price_range - A boolean value which, if set to true, allows a price range to be specified such that the resulting deals will fall between the minimum and maximum prices (inclusive). Specifying this value requires one or both of price_range_min and price_range_max to be specified.
* price_range_min - The minimum price cutoff for returned deals.
* price_range_max - The maximum price cutoff for returned deals.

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

#### <font color="green">Today's Deals Within Price Range</font>
Retrieve a list of today's deals that fall between $5 and $10 inclusive

    GET /deal?price_range=true&min_price=5&max_price=10

#### <font color="green">Today's Deals Less than a Given Price</font>
Retrieve a list of today's deals that are less than or equal to $5

    GET /deal?price_range=true&max_price=5

#### <font color="green">Today's Deals More than a Given Price</font>
Retrieve a list of today's deals that are more than or equal to $10

    GET /deal?price_range=true&min_price=10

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

* price_range - Same functionality as for deals.
* price_min - Same functionality as for deals.
* price_max - Same functionality as for deals.
* year - The year for which to retrieve black friday ads. <font color="red">This is for the app's use only(?)</font>

### <font color="green">Black Friday Ads</font>
Retrieve a list of black friday ads.

    GET /blackfriday

### <font color="green">Editor's Choice Black Friday Ads</font>
Retrieve a list of the editor's choice black friday ads.

    GET /blackfriday/choice

### <font color="green">Black Friday Ad Details</font>
Retrieve extended details on a black friday ad.

    GET /blackfriday/<ad id>

## Features

### <font color="green">Feature Articles</font>
Retrieve a list of our feature articles

    GET /feature

### <font color="green">Feature Article Details</font>
Retrieve extended details for a feature article

    GET /feature/<feature id>

## Sweepstakes <font color="red">really?</font>

### <font color="green">Sweepstakes</font>
Retrieve a list of current sweepstakes

    GET /sweepstake

# Other Stuffs (i.e., metadata)

## Common Inputs

* lct - When retrieving lists, only retrieve data that have been added since the time specified.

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

### <font color="green">Black Friday Categories</font>
Retrieve a list of categories with black friday ads.

    GET /category/blackfriday

## Manufacturers

### <font color="green">Manufacturers</font>
Retrieve a list of manufacturers corresponding to today's deals

    GET /manufacturer

### <font color="green">Manufacturers for Current Deals</font>
Retrieve a list of manufacturers corresponding to deals which dealnews considers current.

    GET /manufacturer/current

### <font color="green">All Manufacturers</font>
Retrieve all manufacturers available.

    GET /manufacturer

### <font color="green">Black Friday Manufacturers</font>
Retrieve a list of manufacturers with black friday ads.

    GET /manufacturer/blackfriday
