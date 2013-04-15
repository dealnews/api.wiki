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

# Errors
TBD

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

## <font color="green">Set Notify</font>
Configure a device to receive alerts. This registers a device with dealnews' alert system. The POST data must include the 'aid' key with the devices unique application id as the value:

    POST /notify
    Authorization: DN api-key:message-signature-hash
    x-dn-date: utc-timestamp
    Content-type: application/x-www-form-urlencoded

    aid=<unique application id>

