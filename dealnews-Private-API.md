# Private API Endpoint
The base endpoint for all methods is

    https://api.dealnews.com

Note that *all* private API requests *must* use HTTPS. Furthermore, all private API responses return JSON encoded data.

# Request Headers

## HTTP Verbs
The dealnews API uses a REST_ish_ style interface. The only HTTP verbs supported are GET and POST. **PUT and DELETE are not supported**.

## Authorization
The private API authorization is based on the [Amazon S3 Authentication](http://docs.amazonwebservices.com/AmazonS3/latest/dev/S3_Authentication2.html) model.

An API key and message signature generated from a secret key are required for access to the dealnews API. The API and secret keys are provided by dealnews. The message signature is a HMAC (Hash Message Authentication Code) generated from the request string and the secret key. [Here are instructions](http://github.com/dealnews/api/wiki/HMAC-Generation) on how to generate request signatures for API calls using the secret key.

The HMAC signature generation requires a timestamp. This timestamp must also be present in the request header as x-dn-date and should consist of a full UTC timestamp, e.g. Wed Feb 29 2012 11:56:35 GMT-0600 (CST).

    GET /some/path
    Authorization: DN api-key:message-signature-hash
    x-dn-date: utc-timestamp

# Response Code
All API calls will have a response status returned in the JSON data. The "status" parameter will be a string with three different values:

## success ##
Success status indicates that the response performed as expected.

## fatal_error ##
A fatal error occurs when an API-level failure occurs. For example if an invalid key is provided, a "fatal_error" status will be returned. In iOS, this logic happens in the base-level API call queue level, independent of application code.

Along with a status=fatal_error, a "code" parameter will also be provided.

The following shows the fatal_errors and what should be done when the application receives them.

### 1: ERROR_INVALID_CONTENT_ACCEPT ###
The Content-accept header need not be used. If it is specified, only a value of "application-json" is valid.

### 2: ERROR_INVALID_RESOURCE ###
This resource is not valid. Please let us know if you are having difficulty locating a resource or if you need this resource to be available.

### 3: ERROR_INVALID_CONFIGURATION ###
This is a problem on our end. We have been notified.

### 4: ERROR_MISSING_AUTHORIZATION<br>5: ERROR_INVALID_AUTH_FORMAT<br>6: ERROR_INVALID_AUTH_SPEC ###
These are a problem on your end. (Probably.)

### 7: ERROR_INVALID_API_KEY ###
If this ever gets sent to your app, you should throw away the key that was used in this request and request another.

### 8: ERROR_INVALID_KEY_TYPE ###
You are not allowed to be here.

### 9 - 12 ###
You shouldn't get these.

### 13: ERROR_MISSING_DATE ###
You must provide x-dn-date for those resources that require full authorization + HMAC.

### 14: ERROR_MISSING_SIGNATURE ###
You must provide HMLC for private (e.g., user-related) resources.

### 15: ERROR_INVALID_SECRET_KEY ###
If this ever gets sent to your app, you should throw away the key that was used in this request and request another.

### 16: ERROR_SIGNATURE_MISMATCH ###
We did not get a correct match on the Authorization header's HMAC.

## error ##
If an API resource fails for any reason, the status will be "error." An example of this would be when an incorrect username and password are supplied to login.
If an API call fails for any reason, an error response will be indicated in the JSON response . The error information is provided at the topmost level in the response object.

TBD.

# Automated API Key Creation

## <font color="green">API Key Generation</font>
Mobile devices and toolbar installations must register with dealnews to receive an API key which will allow access the API. The different toolbars (Chrome, Firefox and IE) and mobile apps (IOS Black Friday, IOS dealnews, Android Black Friday and Android dealnews) each include a codebase-specific, generic API key (and shared secret key) which allows API calls to request a device-specific api key and the corresponding shared secret key. 

    GET /register
    Authorization: DN generic-api-key:message-signature-hash
    x-dn-date: utc-timestamp

## <font color="green">Un-register API Key</font>
On application uninstall, the device will un-register its device-specific key.

    GET /unregister
    Authorization: DN api-key:message-signature-hash
    x-dn-date: utc-timestamp

## <font color="green">Ping</font> ##
The application should call the ping endpoint each time it comes to the forefront with the following time constraint. The app should check the time difference between now() and the last time the application came to the forefront to ensure that ping does not get called too often. Simply cycling from app to mail and then directly back to app should not force an additional ping. **Are there any style guidelines on this duration?**
If not, the minimum time between back to back ping calls should be greater than 5 minutes.

    GET /ping
    Authorization: DN api-key

Note that the ping endpoint does not require a HMAC in the authorization.

# Account Access
The private API allows a user to log in to their account and modify user settings. On successful login, the API key is associated with the user account indefinitely.

## <font color="green">Login</font>
Attempt to authenticate the user with an email address and password. This request requires the following parameters to be provided in the POST data:

* email - email address of account holder
* password - account password

[Editor's Note. If this editor's note is absent, the following line doesn't show up as code.]

    POST /login
    Authorization: DN api-key:message-signature-hash
    x-dn-date: utc-timestamp
    Content-type: application/x-www-form-urlencoded

    email=some%40email.com&password=password

## <font color="green">Logout</font>
Disassociate the device from the user account.

    GET /logout
    Authorization: DN api-key:message-signature-hash
    x-dn-date: utc-timestamp

## <font color="green">Create / Edit / Delete Account</font>
Create or edit a user account.

### When creating an account, the POST data must include the following key-value pairs:

* name - the full name of the account holder
* email - email address of account holder
* password - the password to assign to the account

[Editor's Note. If this editor's note is absent, the following line doesn't show up as code.]

    POST /user
    Authorization: DN api-key:message-signature-hash
    x-dn-date: utc-timestamp
    Content-type: application/x-www-form-urlencoded

    name=your%20name&email=some%40email.com&password=password

### When editing an account, the POST data must include the password and can include any of the following key-value pairs:

* password - the password assigned to the account.
* firstname - first name of the account holder
* lastname - last name of the account holder
* email - email address of account holder
* address1 - street address
* address2 - secondary street information
* city - city
* state - state
* postal - postal code
* email_format - one of HTML or TEXT
* newsletter_subscriptions - comma delimited list of zero or more of the following: dn_select, dn_daily, dn_blackfriday, dm_select <font color="red">TODO: how to make this list dynamic?</font>

[Editor's Note. If this editor's note is absent, the following line doesn't show up as code.]

    POST /user
    Authorization: DN api-key:message-signature-hash
    x-dn-date: utc-timestamp
    Content-type: application/x-www-form-urlencoded

    password=password&...

### When deleting an account, the POST data must be empty

    POST /user
    Authorization: DN api-key:message-signature-hash
    x-dn-date: utc-timestamp

## <font color="green">Account Information</font>
Retrieve account information. Also retrieves newsletter settings and summary list of alerts.

    GET /user
    Authorization: DN api-key:message-signature-hash
    x-dn-date: utc-timestamp

## <font color="green">Alert Details</font>
Retrieve details for an alert.

    GET /user/alert/<alert id>
    Authorization: DN api-key:message-signature-hash
    x-dn-date: utc-timestamp

## <font color="green">Update Alert</font>
Update alert information. POST data must include key-value pairs of the data to be updated. Valid keys are:

* store - the store id to which the alert is associated
* keywords - keywords for the alert
* category - the category id to which the alert is associated
* email - boolean value indicating the alert is sent to email address on file
* all_devices - boolean value indicating the alert should be sent to all mobile devices on file
* locality - ???? <font color="red">What defines a locality?</font>

[Editor's Note. If this editor's note is absent, the following line doesn't show up as code.]

    POST /user/alert/<alert id>
    Authorization: DN api-key:message-signature-hash
    x-dn-date: utc-timestamp
    Content-type: application/x-www-form-urlencoded

    store=1234&keywords=receiver,audio&...

## <font color="green">Create Alert</font>
Create a new alert. POST data must include key-value paris of the new alert data. Valid keys are same as for "Update Alert" above. At a minimum, either the keywords or store parameter must be specified.

    POST /user/alert
    Authorization: DN api-key:message-signature-hash
    x-dn-date: utc-timestamp
    Content-type: application/x-www-form-urlencoded

    keywords=receiver,audio&...

## <font color="green">Delete alert</font>
Delete an alert. When the POST data is empty, this alert will be deleted.

    POST /user/alert/<alert id>
    Authorization: DN api-key:message-signature-hash
    x-dn-date: utc-timestamp

## <font color="green">Save Content</font>

## <font color="green">Remove Saved Content</font>

## <font color="green">Post a Comment</font>

## <font color="green">Set Notify</font>
Configure a device to receive alerts. This registers a device with dealnews' alert system. The POST data must include the 'aid' key with the devices unique application id as the value:

    POST /notify
    Authorization: DN api-key:message-signature-hash
    x-dn-date: utc-timestamp
    Content-type: application/x-www-form-urlencoded

    aid=<unique application id>