# Private API Endpoint
The base endpoint for all methods is

    https://ask.dealnews.com

Note that *all* private API requests *must* use HTTPS.

# Request Headers

## HTTP Verbs
The dealnews API uses a REST_ish_ style interface. The only HTTP verbs supported are GET and POST. **PUT and DELETE are not supported**.

## Authentication
The private API authentication is based on the [Amazon S3 Authentication](http://docs.amazonwebservices.com/AmazonS3/latest/dev/S3_Authentication2.html) model.

An API key and message signature generated from a secret key are required for access to the dealnews API. The API and secret keys are provided by dealnews. The message signature is a HMAC (Hash Message Authentication Code) generated from the request string and the secret key. [Here are instructions](http://github.com/dealnews/api/wiki/HMAC-Generation) on how to generate request signatures for API calls using the secret key.

The HMAC signature generation requires a timestamp. This timestamp must also be present in the request header as x-dn-date and should consist of a full UTC timestamp, e.g. Wed Feb 29 2012 11:56:35 GMT-0600 (CST).

    GET /some/path
    Authentication: DN api-key:message-signature-hash
    x-dn-date: utc-timestamp

# Errors
TBD

# Automated API Key Creation

## <font color="green">API Key Generation</font>
Mobile devices and toolbar installations must register with dealnews to receive an API key which will allow access the API. The different toolbars (Chrome, Firefox and IE) and mobile apps (IOS Black Friday, IOS dealnews, Android Black Friday and Android dealnews) each include a codebase-specific, generic API key (and shared secret key) which allows API calls to request a device-specific api key and the corresponding shared secret key. 

    POST /register
    Authentication: DN generic-api-key:message-signature-hash
    x-dn-date: utc-timestamp

No POST data is required in this request.

<font color="red">TODO: Is this failsafe?</font>

## <font color="green">Un-register API Key</font>
On application uninstall, the device will un-register its device-specific key.

    POST /unregister
    Authentication: DN api-key:message-signature-hash
    x-dn-date: utc-timestamp

No POST data is required in this request.

# Account Access
The private API allows a user to log in to their account and modify user settings. On successful login, the API key is associated with the user account either indefinitely (if 'indefinite=true' is passed in the POST data) or for a limited amount of time (10 minutes). Subsequent calls to the API reset the 10 minute counter.

## <font color="green">Login</font>
Attempt to authenticate the user with an email address and password. This request requires the following parameters to be provided in the POST data:

* email - email address of account holder
* password - account password

Furthermore, if the user decides to remain logged in to the API indefinitely, the following parameter can be provided in the POST data:

* indefinite=true

    POST /login
    Content-type: application/x-www-form-urlencoded

    email=some%40email.com;password=password;indefinite=true

## <font color="green">Account Information</font>
Retrieve account information. Also retrieves newsletters and alerts.

    GET /user/<user id>

## <font color="green">Update Account Information</font>
Update account information. POST data must include key-value pairs of the data to be updated. Valid keys are:

* name - full name associated with the account
* email - email address of account holder
* address1 - street address
* address2 - secondary street information
* city - city
* state - state
* postal - postal code
* email_format - one of HTML or TEXT
* newsletter_subscriptions - comma delimited list of zero or more of the following: dn_select, dn_daily, dn_blackfriday, dm_select

[Editor's Note. If this editor's note is absent, the following line doesn't show up as code.]

    POST /user/<user id>
    Content-type: application/x-www-form-urlencoded

## <font color="green">Delete Account</font>
Delete a dealnews account. When the POST data is empty, the account will be removed.

    POST /user/<user id>
    Content-type: application/x-www-form-urlencoded

## Alerts
Retrieves a list of alerts for the user.

    GET /user/<user id>/alert

## <font color="green">Alert Details</font>
Retrieves details for a specific alert.

    GET /user/<user id>/alert/<alert id>

## <font color="green">Update Alert</font>
Update alert information. POST data must include key-value pairs of the data to be updated. Valid keys are:

* store - the store id to which the alert is associated
* keywords - keywords for the alert
* category - the category id to which the alert is associated
* email - boolean value indicating the alert is sent to email address on file
* mobile - boolean value indicating the alert is sent to the mobile devices on file <font color="red">Should we allow for device-specific alerts? Methinks yes but this requires some changes to code & db.</font>

[Editor's Note. If this editor's note is absent, the following line doesn't show up as code.]

    POST /user/<user id>/alert/<alert id>

## <font color="green">Create Alert</font>
Create a new alert. POST data must include key-value paris of the new alert data. Valid keys are same as for "Update Alert" above.

    POST /user/<user id>/alert

## <font color="green">Delete alert</font>
Delete an alert. When the POST data is empty, this alert will be deleted.

    POST /user/<user id>/alert/<alert id>