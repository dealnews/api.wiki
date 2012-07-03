# <font color="#000055">Public API Endpoint</font>
The base endpoint for all methods is

    https://api.dealnews.com

The dealnews API is a REST_ish_ style interface. See [this article](http://en.wikipedia.org/wiki/REST) for a complete writeup on REST. An important aspect of a REST style API is the concept of resources with uniquely defined URIs. The dealnews API includes several resources that can be consumed including primary content such as deals (https://api.dealnews.com/deals) and coupons (https://api.dealnews.com/coupons) as well as ancillary content for stores (https://api.dealnews.com/stores), categories (https://api.dealnews.com/categories) and brands (https://api.dealnews.com/brands). (From this point on, all references to URIs are assumed to be referenced from the base endpoint.) Below these top-level resources may be sub-resources allowing for different results to be returned. For example, /deals/choice will provide only the Editor's Choice deals from the list returned by /deals call.

# <font color="#000055">Request Headers</font>

## HTTP Verbs
The only HTTP verb supported is GET. **POST, PUT and DELETE are not supported**.

## Authentication
An API key is **required** for access to the dealnews API. This API key is provided by dealnews and replaces the REFCODE that was previously required in the query string in earlier API versions. The API key must be provided in the _Authentication_ header as shown in the example below:

    Authentication: DN your-api-key-here

## Return Data Formatting
The desired format of the API output data is specified by providing the Content-Accept header. Acceptable formats are JSON and XML. If this header is not specified, the format will default to JSON. Valid headers are:

    Content-Accept: application/json

or

    Content-Accept: text/xml

# <font color="#000055">A Note About REFCODEs</font>
Previous versions of the dealnews API required a reference code (REFCODE) to be supplied on the query string of every API call. The new API's API key replaces the REFCODE so that it is no longer required to be provided in API calls. However, some consumers preferred to "customize" their REFCODE by appending a hyphen and a custom alphanumeric string to their REFCODE. This allows one to uniquely identify the dealnews API calls from different regions of a website.

Although the REFCODE parameter is not required, the capability to provide custom REFCODE remains. As a dealnews partner, you will receive a REFCODE and can provide custom REFCODEs on any API call. Simply provide your custom REFCODE in the refcode parameter on the query string and those results will be tagged with your custom REFCODE.

Please note that the base REFCODE (the code before the hyphen) must match exactly the REFCODE that was provided to you. If it does not an error will be thrown. Also, everything preceding the hyphen must only be an alpha-numeric character (a-z, A-Z, 0-9).

# <font color="#000055">Errors</font>
All responses will provide an indication on the success or failure of the API call.

# <font color="#000055">Common Inputs</font>
The following inputs can be provided on the query string for any API call

* refcode - Results will be tagged with the refcode provided.
* limit - An integer value that limits the number of returned items. A maximum limit is enforced and will be the default limit if one is not provided. The maximum varies depending on the API resource being requested.
* start - An integer which allows for pagination of returned content if the number of items matched exceeds the number of items returned (the limit).
* sort - A string value which allows sorting of the returned content. The valid sort values depends on the API resource being requested.

# <font color="#000055">Primary Content - Deals, Coupons, Black Friday Ads and the like</font>

## <font color="#000099">Deals</font>
The structure of the deals resource is as follows:

    /deals
            /choice
            /today
            /edition/<YYYY-MM-DD>
            /choice
            /local/<locality>
            /search

Furthermore, you can appended /stores, /categories or /brands to any of the above resources to retrieve the associated ancillary content related to the provided content. For example,

    /deals/today/stores
    /deals/edition/2012-07-01/categories
    /deals/local/baltimore/brands

* The default and maximum limit for returned deals is 100
* The valid search parameters are "hottness" and "date". The default value is "date"

### <font color="#3333AA">Current Deals</font>

    GET /deals

### <font color="#3333AA">Current Editor's Choice Deals</font>

    GET /deals/choice

### <font color="#3333AA">Deals for a specific day</font>

    GET /deals/edition/<YYYY-MM-DD>

### <font color="#3333AA">Today's Deals</font>
Equivalent to /deals/edition/<YYYY-MM-DD> using today's date

    GET /deals/today

### <font color="#3333AA">Local Deals</font>

    GET /deals/local/<locality>

### <font color="#3333AA">Search For Deals</font>

    GET /deals/search?...

#### Inputs
* expired
* ended
* masked <font color="red">(really?)</font>
* categories
* stores
* brands
* min_publication_date
* max_publication_date
* min_price
* max_price

#### Sub Resources

##### Stores
Retrieve a list of all the brands corresponding to retrieved deals

    GET /deals/.../stores

##### Categories
Retrieve a list of all the categories corresponding to retrieved deals

    GET /deals/.../categories

##### Brands
Retrieve a list of all the brands corresponding to retrieved deals

    GET /deals/.../brands

## <font color="#000099">Coupons</font>

### Inputs
* refcode
* start
* limit
* sort
* stores
* categories
* brands
* min_publication_date
* max_publication_date

## features

## podcasts

## black friday