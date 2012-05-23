# <font color="#000055">Public API Endpoint</font>
The base endpoint for all methods is

    http://ask.dealnews.com

# <font color="#000055">Request Headers</font>

## HTTP Verbs
The dealnews API uses a REST_ish_ style interface. The only HTTP verbs supported are GET and POST. **PUT and DELETE are not supported**.

## Authentication
An API key is required for access to the dealnews API. This API key is provided by dealnews and replaces the REFCODE that was previously required in the query string in earlier API versions.

    GET /some/path
    Authentication: DN api-key

## Return Data Formatting
The desired format of the API output data is specified by providing the Content-Accept header. Acceptable formats are JSON, HTML and XML. If this header is not specified, the format will default to JSON. Valid headers:

    Content-Accept: application/json

or

    Content-Accept: text/html

or

    Content-Accept: text/xml

# <font color="#000055">Errors</font>
TBD

# <font color="#000055">Primary Content - Deals, Coupons, Black Friday Ads and the like</font>

## <font color="#000099">Deals</font>

### Inputs
* refcode
* start
* limit
* sort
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

### <font color="#3333AA">Current Deals</font>

    GET /deals

### <font color="#3333AA">Deals for a specific day</font>

    GET /deals/edition/<yyyy-mm-dd>

### <font color="#3333AA">Today's Deals</font>
Equivalent to /deals/edition/yyyy-mm-dd using today's date

    GET /deals/today

### <font color="#3333AA">Local Deals</font>

    GET /deals/local/<locality>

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

## choice

## black friday