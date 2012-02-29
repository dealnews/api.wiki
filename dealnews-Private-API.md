# Private API Endpoint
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

# Errors
See [Public API Endpoint](https://github.com/dealnews/api/wiki/dealnews-Content-API) for details.

# Automated API Key Creation

## <font color="green">API Key Generation</font>
Mobile devices must register with dealnews in order to access the API. The different mobile apps (IOS black friday, IOS dealnews, android black friday and android dealnews) each include a codebase-specific, generic API key (and shared secret key) which allows API calls to request a device-specific api key and the corresponding shared secret key. 

    POST /register/<generic key>

<font color="red">TODO: how can we prevent abuse? Traffic can be observed to capture the API key and shared secret key. This can then be used to forge requests. Resulting links' REFCODEs can then be altered.</font>
<font color="green">Do we care?</font>

### Register Without Push Notifications
This use-case is used when the user decides not to receive push notifications. No POST information is supplied.

### Register With Push Notifications / No Account
This use-case is used when the user decides to receive push notifications. POST information must include the device ID.

<font color="red">Can we ditch this? TODO: pros & cons</font>

### Register With Push Notifications / With Account
This use-case is used when the user decides to receive push notifications and tie the device to a 'real' dealnews account. POST information must include the device ID as well as the username and password of the account to which the device will be associated.

## <font color="green">Un-register Device</font>
On application uninstall, the device will un-register its device-specific key.

    POST /unregister/<device-specific key>

# User

## <font color="green">Account Information</font>
Retrieve account information. Also retrieves newsletters and alerts.

    GET /user/<user id>

## <font color="green">Update Account Information</font>
Update account information. POST data must include key-value pairs of the data to be updated. Valid keys are:

* name
* email
* address
* message format
* newsletter subscriptions

[Editor's Note. If this editor's note is absent, the following line doesn't show up as code.]

    POST /user/<user id>

## <font color="green">Delete Account</font>
Delete a dealnews account. When the POST data is empty, the account will be deactivated.

    POST /user/<user id>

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
